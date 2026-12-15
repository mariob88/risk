# El agente MCTS

El agente de juego implementa **Monte Carlo Tree Search** (MCTS). Este documento explica la teoría
en breve y cómo se implementa en cada método del proyecto.

> El módulo se llama `mcst_agent.py` (errata histórica de *MCTS*); el algoritmo es MCTS estándar.

---

## Idea

MCTS construye un árbol de búsqueda de forma **asintótica**: en lugar de explorar el espacio de
estados en profundidad (minimax), lanza simulaciones aleatorias (*rollouts*) desde la raíz y va
concentrando las visitas en las ramas que mejor resultado dan, mediante una política de
exploración/explotación basada en **UCB** (Upper Confidence Bound).

Cada iteración del ciclo consta de 4 fases:

```mermaid
graph LR
    S[1. Selección<br/>bajar por UCB] --> E[2. Expansión<br/>añadir hijos]
    E --> R[3. Rollout<br/>política aleatoria]
    R --> B[4. Backup<br/>propagar resultado]
    B --> S
```

---

## Implementación en el proyecto

### Estructura del árbol (`node_tree.py → Node_Tree`)

Cada nodo del árbol representa una **acción** `(id_atacante, id_objetivo)`:

| Atributo | Significado |
|---|---|
| `accion` | Tupla `(ataque, objetivo)`; `(0, 0)` codifica **pasar** |
| `parent` | Nodo padre |
| `children` | `{accion → Node_Tree}` |
| `nvisited` | Veces que el nodo ha sido visitado |
| `reward` | Puntuación acumulada/media (según fase del backup) |
| `ucb` | Valor de selección cacheado |

**Fórmula UCB** (`Node_Tree.calculo_ucb`):

```
UCB = reward + 2 · √( ln(N) / nvisited )
```

donde `N` es el número total de simulaciones (se pasa como argumento `simulaciones`) y
`nvisited` las visitas del nodo. Un nodo nunca visitado devuelve `+∞`, garantizando que se
explore al menos una vez.

### Fases del ciclo (`mcst_agent.py → McstAgent`)

#### 1. Selección — `select_node(simulaciones)`

Desde la raíz, mientras el nodo actual tenga hijos:

- Se elige el hijo con **mayor UCB** (`max(..., key=calculo_ucb)`).
- Se aplica la acción de ese nodo al estado simulado (`State.jugada`). Si la acción resulta
  ilegal en el estado clonado (`KeyError`), se reintenta con un hijo aleatorio.
- Se para en el primer nodo con `nvisited == 0` (aún sin explorar).

Si se llega a una hoja sin hijos, se **expande** y se elige un hijo al azar para continuar.

#### 2. Expansión — `expand(parent, state)`

- Si el estado ya tiene ganador, no se expande (devuelve `False`).
- Se crea un hijo por cada acción de `State.acciones_posibles()`
  (territorio propio con heurística > 0 y > 1 soldado → cada vecino enemigo).
- Se añade además el nodo **pasar** `(0, 0)`, que en la simulación cambia el turno y aplica
  refuerzos/reordenación (`State.jugada`).

#### 3. Rollout — `roll_out(state)`

Política **aleatoria**: se repite `State.accion_aleatoria()` + `State.jugada()` hasta que
`State.winner()` indique fin de partida. Devuelve `(True, ±1)` según quién ganó.

> La calidad del rollout determina el aprendizaje del árbol; mejorar la política de
> `accion_aleatoria` (p. ej. heurística en vez de uniforme) es la extensión más directa.

#### 4. Backup — `backup(node, winner, n_rollout)`

- En la hoja: `nvisited += 1`, `reward += puntuación` (±1 según vencedor).
- Ascendiendo hacia la raíz: cada ancestro incrementa `nvisited` y recalcula su `reward` como la
  **media de las recompensas de sus hijos**, y actualiza su UCB.

### Búsqueda y límite — `tipo_busqueda`

`McstAgent.tipo_busqueda(limite_tiempo, max_rollouts)` delega en:

- `busqueda_tiempo(limite_tiempo)`: itera mientras `time.perf_counter() - inicio < limite_tiempo`.
- `busqueda_rollouts(max_rollouts)`: itera un número fijo de simulaciones.

Ambas imprimen al terminar el nº de rollouts y el tiempo empleado. En `main.py` el humano elige
qué criterio usar (`tipo = 1` → tiempo, `tipo = 2` → rollouts). Como orientación, ~5000
simulaciones por 30 segundos en el hardware de desarrollo.

### Elección de la mejor acción — `best_move()`

Devuelve la acción del hijo de la raíz con **mayor `nvisited`**; si hay empates, se elige uno al
azar entre ellos. La acción se aplica en `Player.attack_IA` con una única tirada de dados real.

---

## Parámetros y puntos ajustables

| Parámetro | Dónde | Efecto |
|---|---|---|
| `tipo` / `limite` | consola en `main.py` | Criterio y magnitud de la búsqueda de la IA |
| `umbral = 0.20` | `mcst_agent.py` | Declarada pero **no usada** aún (reservada para podas/exploración) |
| Constante del UCB (`2·√…`) | `node_tree.py` | Peso exploración/explotación; subirlo favorece explorar ramas nuevas |
| Política de rollout | `estado.py → accion_aleatoria` | Aleatoria uniforme; candidate a heurística |
| Empate en `best_move` | `mcst_agent.py` | Aleatorio entre máximos visitados; puede ser determinista |

## Diagnóstico

`McstAgent` incluye utilidades de depuración:

- `print_tree()`: volcado indentado de los primeros niveles del árbol.
- `print_primeros_hijos()`: hijos directos de la raíz con sus estadísticas.

Ambas están comentadas en las funciones de búsqueda; descomentándolas se inspecciona el árbol
después de cada turno.
