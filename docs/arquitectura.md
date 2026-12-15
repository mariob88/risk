# Arquitectura

Este documento describe cómo están organizados los módulos del proyecto, cómo fluyen los datos
durante una partida y qué decisiones de diseño conviene conocer antes de modificar el código.

---

## Vista general de módulos

```mermaid
graph TD
    main["main.py<br/>punto de entrada<br/>grafo + GUI + bucle de juego"]
    player["player.py<br/>Player<br/>ataques, dados, tropas"]
    estado["estado.py<br/>State<br/>estado para simulación"]
    mcst["mcst_agent.py<br/>McstAgent<br/>búsqueda MCTS"]
    nodetree["node_tree.py<br/>Node_Tree<br/>nodo del árbol de búsqueda"]
    nodes["nodes.py<br/>Node<br/>territorio del mapa"]

    main -->|"crea y dibuja"| nodes
    main -->|"crea"| player
    main -->|"lanza"| player
    player -->|"usa"| estado
    player -->|"usa"| mcst
    estado -->|"jugada → tira_dados"| player
    mcst -->|"selección / expansión"| nodetree
    mcst -->|"simula"| estado
```

| Módulo | Responsabilidad |
|---|---|
| `main.py` | Construcción del mapa (grafo NetworkX), GUI (Tkinter + Matplotlib), bucle principal de la partida y repartición inicial de tropas. |
| `player.py` | Lógica de un jugador: ataque (IA y humano), tirada de dados, colocación de refuerzos, reordenación de tropas, bono de continentes y actualización de heurísticas. |
| `estado.py` | Envoltorio del estado del juego **para la simulación**: genera las acciones posibles, juega acciones aleatorias (rollouts) y detecta la victoria. |
| `mcst_agent.py` | Agente MCTS: selección UCB, expansión del árbol, rollout aleatorio, backup y elección de la mejor acción. |
| `node_tree.py` | Nodo del **árbol de búsqueda** (acción, padre, hijos, visitas, recompensa, UCB). |
| `nodes.py` | **Territorio** del mapa: identificador, propietario, soldados, vecinos y heurística (BSR normalizada). |

> Nota sobre nomenclatura: `nodes.py` define los **territorios** del mapa (`Node`), mientras que
> `node_tree.py` define los nodos del **árbol de búsqueda** (`Node_Tree`). Son cosas distintas.

---

## Flujo de una partida

### 1. Inicialización (`main.py → initialize()`)

1. Se define el grafo `riskMap` (NetworkX) con 17 territorios (IDs 1–17) y sus aristas de
   vecindad. Los conjuntos de continentes (`europa`, `africa`, `sudamerica`) se usan para el bono
   de refuerzos.
2. Se crea un `Player` "None" (`_num = 0`) que actúa como **propietario neutral** inicial de todos
   los territorios (con 0 soldados).
3. Se crea el diccionario `total_map`: `{id → Node}` con un `Node` por territorio, y se fijan los
   vecinos de cada territorio (`set_neighbours`).
4. Se crean los dos jugadores (`Player(1, ...)` humano y `Player(2, ...)` IA), cada uno con 10
   soldados que se colocan uno a uno en territorios neutrales o propios
   (`Player.inicializar_sold_terr`).
5. Se calcula la heurística de cada territorio (`Node.create_heuristica`) y se actualiza la de cada
   jugador (`Player.actualizar_heur`).
6. Se abre la ventana de estado inicial y se devuelve `(player1, player2)`.

### 2. Bucle de juego (`main.py → __main__`)

Mientras **ambos** jugadores posean al menos un territorio:

- **Turno humano (Jugador 1):**
  1. `Player.sold_continentes()` — bono de refuerzos: `10 + 5 × (continentes completos)`.
  2. Ventana *colocar soldados* → `Player.put_soldiers_human` (valida que el territorio sea tuyo,
     que no excedas tus reservas y que el número sea positivo).
  3. Ventana *atacar* → `Player.attack_human` (valida propiedad, adjacency y que el objetivo no
     sea tuyo) → `Player.tira_dados2`.
  4. Ventana *reordenación* → `Player.reordenacion_human` (valida propiedad y existencia de
     camino con `nx.has_path`).
- **Turno IA (Jugador 2):**
  1. `Player.sold_continentes()`.
  2. `Player.put_soldiers_in_territory(total_map)` — reparto de refuerzos (ver
     [reglas del juego](reglas-del-juego.md)).
  3. `Player.attack_IA(...)` — lanza la búsqueda MCTS y aplica la mejor acción; repite la búsqueda
     mientras la IA siga teniendo ataques disponibles.
  4. `Player.reordenacion(total_map)` — consolida tropas de territorios poco relevantes hacia el
     de mayor heurística.
- Al final de cada ronda se muestra la ventana de estado (`draw_graph_IA`).

### 3. Fin de la partida

El bucle termina cuando `len(player.get_nodesHolded()) == 0` para alguno de los dos jugadores.
`State.winner()` (usado dentro de la simulación) aplica el mismo criterio.

---

## La IA: simulación vs. realidad

Es la decisión de diseño más importante del proyecto:

```
estado real (total_map, players)
        │  copy.deepcopy  (en Player.attack_IA)
        ▼
State + McstAgent ──► N rollouts con política aleatoria
        │                (cada rollout clona el estado)
        ▼
best_move() ──► se aplica al estado real con una sola tirada de dados
```

- `Player.attack_IA` copia el jugador y el mapa completo antes de buscar; el MCTS juega **contra sí
  mismo** sobre esas copias y el tablero real solo se ve afectado por la acción elegida.
- `McstAgent.__init__` también hace `deepcopy` del estado y del jugador que recibe.
- Cada rollout parte de un `State` clonado y se resuelve con `State.accion_aleatoria` +
  `State.jugada` hasta que `State.winner()` indica fin.

Consecuencia: el coste de cada búsqueda es proporcional al número de rollouts, y la calidad de la IA
depende de cuántas simulaciones se le concedan por turno (límite de segundos o de rollouts).

---

## Decisiones de diseño y notas

- **Grafos para el mapa**: la topología del juego es literalmente un grafo no dirigido;
  NetworkX resuelve vecindad (`Node._neighbours`) y conectividad (`nx.has_path` en reordenación).
- **Layout estable**: `nx.spring_layout(..., seed=888)` fija la disposición de los nodos entre
  ventanas, de modo que el jugador siempre ve el mapa en las mismas posiciones.
- **Colores**: jugador 1 (humano) `#F50707` (rojo), jugador 2 (IA) `#07F507` (verde),
  neutral `#6E7A6E` (gris).
- **Variables globales**: `main.py` comparte `riskMap`, `total_map`, los continentes y `list_cont`
  mediante `global`. Funciona porque el proyecto es un script de un solo proceso, pero es lo primer
  que convendría encapsular (p. ej. en una clase `Mapa` o `Juego`) si el proyecto crece.
- **`mcst_agent.py`**: el nombre del módulo conserva la errata *MCST* (por *MCTS*). Se mantiene
  para no romper imports existentes.
- **Constante `umbral`** en `mcst_agent.py`: declarada (`umbral = 0.20`) pero no utilizada en la
  versión actual; queda como punto de partida futuro (p. ej. para podas o límites de exploración).
- **Mapa ampliable**: los territorios de Norteamérica, Asia y Australia están definidos (comentados)
  en `main.py`; activarlos exige descomentar sus conjuntos, aristas y entradas de `list_cont`.

---

## Cómo ampliar el proyecto (pistas)

| Quiero... | Dónde mirar |
|---|---|
| Añadir continentes al mapa | `main.py → initialize()` (conjuntos, aristas, `list_cont`) |
| Cambiar reglas de combate | `player.py → tira_dados / tira_dados2 / tirar_dado` |
| Cambiar el reparto de refuerzos | `player.py → put_soldiers_in_territory, sold_continentes` |
| Mejorar la política de rollouts | `estado.py → accion_aleatoria` |
| Cambiar la selección en el árbol | `mcst_agent.py → select_node`, `node_tree.py → calculo_ucb` |
| Añadir una nueva ventana de interacción | `main.py → draw_graph_*` |
