# Risk con agente MCTS

Versión reducida del juego de mesa **Risk** en la que una inteligencia artificial basada en
**Búsqueda del Árbol de Monte Carlo (MCTS)** juega contra un humano.

El mapa del juego se representa como un **grafo** (territorios = nodos, fronteras = aristas)
usando [NetworkX](https://networkx.org/), y el estado de la partida se visualiza con
[Matplotlib](https://matplotlib.org/) embebido en ventanas de [Tkinter](https://docs.python.org/es/3/library/tkinter.html).

> **Aviso**: este proyecto nació como un **Trabajo Fin de Grado (TFG) de Universidad**. El código
> es un ejercicio académico: contendrá fallos y no está diseñado para uso en producción.
> Se publica tal cual, con fines educativos y de estudio del algoritmo MCTS.

---

## Contenido

- [Características](#características)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Cómo jugar](#cómo-jugar)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Arquitectura (resumen)](#arquitectura-resumen)
- [El agente MCTS (resumen)](#el-agente-mcts-resumen)
- [Experimentos y resultados](#experimentos-y-resultados)
- [Documentación completa](#documentación-completa)

---

## Características

- **Mapa reducido de Risk**: 17 territorios repartidos en 3 continentes (África, Sudamérica y Europa).
  Los continentes de Norteamérica, Asia y Australia están contemplados pero comentados, por lo que
  el mapa es fácilmente ampliable.
- **Agente IA con MCTS**: búsqueda Monte Carlo con selección UCB, expansión, *rollouts* aleatorios
  y retropropagación del resultado. La búsqueda puede limitarse por **tiempo** (segundos) o por
  **número de simulaciones**.
- **Modo humano vs IA**: el jugador humano (rojo) actúa mediante ventanas gráficas; la IA (verde)
  juega de forma autónoma.
- **Heurística de territorio** (BSR normalizada) que guía a la IA en objetivos de ataque y
  recolocación de tropas.
- **Visualización interactiva** del grafo en cada turno (colores por propietario y contador de
  soldados por territorio).

## Requisitos

- **Python 3.7+** (desarrollado sobre 3.7 / 3.8).
- Dependencias de Python (ver [`requirements.txt`](requirements.txt)):
  - `networkx` — grafo de territorios y cálculo de caminos (`has_path`).
  - `matplotlib` — dibujo del grafo (`FigureCanvasTkAgg`).
- `tkinter` — suele venir incluido con Python. En Linux puede instalarse por separado:
  - Debian/Ubuntu: `sudo apt install python3-tk`
  - Arch: `sudo pacman -S tk`

## Instalación

```bash
# 1. Clona el repositorio
git clone https://github.com/mariob88/risk.git
cd risk

# 2. (Recomendado) Crea y activa un entorno virtual
python3 -m venv .venv
source .venv/bin/activate

# 3. Instala las dependencias
pip install -r requirements.txt
```

## Cómo jugar

Ejecuta el punto de entrada:

```bash
python main.py
```

Al iniciar:

1. Se construye el mapa (grafo de 17 territorios) y se reparten **10 soldados iniciales** a cada
   jugador en territorios neutrales/propios.
2. El programa pregunta el **límite de búsqueda de la IA**:
   - `1` → límite en **segundos** por turno de la IA.
   - `2` → límite en **número de simulaciones (rollouts)**.
   Como orientación, en 30 segundos se realizan ~5000 simulaciones.
3. Comienza la partida. **Tú eres el jugador rojo (Jugador 1)**; la IA es el jugador verde (Jugador 2).

### Turno humano

Cada turno humano abre, en secuencia, tres ventanas con el grafo del mapa:

| Ventana | Acción | Controles |
|---|---|---|
| **Colocar soldados** | Reparte tus refuerzos entre tus territorios | Introduce `ID donde posicionar soldados` y `Número de soldados que colocar`, pulsa **Colocar**. Puedes repetirlo hasta agotar refuerzos. |
| **Atacar** | Realiza un ataque | Introduce `ID del territorio de ataque` (tuyo, con >1 soldado) y `ID del territorio objetivo` (vecino enemigo), pulsa **Atacar**. |
| **Reordenación** | Traslada tropas entre tus territorios | Introduce `ID de origen`, `Número de soldados que mover` e `ID objetivo`, pulsa **Trasladar**. |

Cierra cada ventana con su botón (**Siguiente acción** / **Terminar turno**) para pasar a la fase
o turno siguiente. Al final de cada ronda se muestra una ventana de estado (botón **Next turn**).

### Turno de la IA

La IA realiza automáticamente sus tres fases: refuerzos de continentes → colocación de soldados →
ataques (con búsqueda MCTS, que imprime por consola el número de rollouts, el tiempo de búsqueda y
la mejor acción seleccionada) → reordenación de tropas.

### Victoria

La partida termina cuando un jugador se queda **sin territorios**.

> **Reglas completas del juego** (mapa, refuerzos, dados, heurística):
> [`docs/reglas-del-juego.md`](docs/reglas-del-juego.md)

## Estructura del repositorio

```
risk/
├── main.py                  # Punto de entrada: grafo, GUI (Tkinter/Matplotlib), bucle de juego
├── player.py                # Clase Player: ataques, dados, colocación y reordenación de tropas
├── estado.py                # Clase State: estado del juego para las simulaciones de la IA
├── mcst_agent.py            # Clase McstAgent: agente MCTS (selección UCB, rollout, backup)
├── nodes.py                 # Clase Node: territorio (propietario, soldados, vecinos, heurística)
├── node_tree.py             # Clase Node_Tree: nodo del árbol de búsqueda MCTS
├── requirements.txt          # Dependencias de Python
├── resultados/               # Registros de experimentos (victorias por configuración)
└── docs/                    # Documentación detallada
    ├── arquitectura.md
    ├── reglas-del-juego.md
    ├── agente-mcts.md
    ├── estructura-del-repo.md
    └── resultados-experimentos.md
```

> Nota: el nombre del módulo `mcst_agent.py` conserva una errata histórica (*MCTS* → *MCST*).
> Se mantiene tal cual para no romper imports; el algoritmo implementado es MCTS estándar.

## Arquitectura (resumen)

```mermaid
graph TD
    main["main.py<br/>grafo + GUI + bucle de juego"] --> player["player.py<br/>Player"]
    main --> nodes["nodes.py<br/>Node (territorio)"]
    player --> estado["estado.py<br/>State"]
    player --> mcst["mcst_agent.py<br/>McstAgent"]
    estado --> nodes
    mcst --> nodetree["node_tree.py<br/>Node_Tree"]
    mcst --> estado
```

Idea central: la IA nunca modifica el tablero real directamente. Para cada búsqueda crea una
**copia profunda** (`copy.deepcopy`) del estado y juega contra sí misma; solo la **mejor acción**
elegida se aplica al estado real. Esto mantiene el juego separado de la simulación.

Detalle completo: [`docs/arquitectura.md`](docs/arquitectura.md)

## El agente MCTS (resumen)

El agente repite el ciclo clásico de MCTS hasta agotar el límite (tiempo o rollouts):

1. **Selección** — descende por el árbol eligiendo en cada nivel el hijo con mayor valor **UCB**:
   `UCB = recompensa + 2·√(ln(N) / n)`
2. **Expansión** — añade como hijos del nodo hoja todas las acciones de ataque posibles
   (territorio atacante → territorio objetivo) más la acción de **pasar** `(0, 0)`.
3. **Rollout** — desde el nodo nuevo se simula la partida con **política aleatoria** hasta la victoria.
4. **Retropropagación (backup)** — se actualizan `nvisited` y `reward` hacia la raíz.

Al terminar, `best_move()` devuelve una de las acciones de la raíz más visitadas (empates aleatorios).

Detalle completo: [`docs/agente-mcts.md`](docs/agente-mcts.md)

## Experimentos y resultados

El directorio [`resultados/`](resultados/) contiene registros manuales de partidas de
evaluación (p. ej. 15 vs 30 vs 45 segundos de búsqueda, colocación proporcional vs no
proporcional). El resumen de cada fichero está en
[`docs/resultados-experimentos.md`](docs/resultados-experimentos.md).

## Documentación completa

| Documento | Contenido |
|---|---|
| [`docs/arquitectura.md`](docs/arquitectura.md) | Módulos, flujo de datos, decisiones de diseño y notas |
| [`docs/reglas-del-juego.md`](docs/reglas-del-juego.md) | Mapa, turnos, refuerzos, combate y victoria |
| [`docs/agente-mcts.md`](docs/agente-mcts.md) | Teoría y implementación del agente MCTS |
| [`docs/estructura-del-repo.md`](docs/estructura-del-repo.md) | Árbol de ficheros y convenciones para ampliar el proyecto |
| [`docs/resultados-experimentos.md`](docs/resultados-experimentos.md) | Resumen de los experimentos registrados |
