# Estructura del repositorio

Árbol de ficheros actual y convenciones para mantener el proyecto ordenado al ampliarlo.

```
risk/
├── main.py                      # Punto de entrada: grafo del mapa, GUI, bucle de juego
├── player.py                    # Clase Player: combate, refuerzos, reordenación
├── estado.py                    # Clase State: estado del juego para simulación (MCTS)
├── mcst_agent.py                # Clase McstAgent: agente MCTS (selección UCB, rollout, backup)
├── nodes.py                     # Clase Node: territorio (propietario, soldados, vecinos, heurística)
├── node_tree.py                 # Clase Node_Tree: nodo del árbol de búsqueda MCTS
├── requirements.txt              # Dependencias de Python
├── README.md                    # Este resumen general
├── .gitignore                   # Ficheros ignorados por Git (__pycache__, entornos, etc.)
├── .vscode/                     # Configuración de editor (VS Code)
├── docs/                        # Documentación detallada
│   ├── arquitectura.md
│   ├── reglas-del-juego.md
│   ├── agente-mcts.md
│   ├── estructura-del-repo.md   # (este fichero)
│   └── resultados-experimentos.md
└── resultados/                   # Registros de experimentos (.txt, formato libre)
    ├── resultados.txt
    ├── resultados1530.txt
    ├── resultados1545.txt
    ├── resultados3045.txt
    ├── resultadosprop15.txt
    └── resultadosprop30.txt
```

## Qué contiene cada capa

| Capa | Ficheros | Descripción |
|---|---|---|
| **Ejecución** | `main.py` | Todo lo relativo a la ventana/interfaz y el arranque vive aquí. |
| **Modelo de juego** | `nodes.py`, `player.py`, `estado.py` | Territorios, jugadores y estado simulable. |
| **Búsqueda** | `mcst_agent.py`, `node_tree.py` | El agente MCTS y su árbol. |
| **Documentación** | `README.md`, `docs/` | Documentos en Markdown (GitHub los renderiza, incluido Mermaid). |
| **Datos de experimento** | `resultados/` | Registros manuales de partidas de evaluación. |

## Convenciones

- **Idioma**: el código y los comentarios están en español; la documentación también.
- **Nombres**: las clases usan `PascalCase` (`Node`, `Node_Tree`, `McstAgent`);
  los métodos, `snake_case`. Los atributos privados de `Node`/`Player` llevan prefijo `_`
  (aunque se accede a ellos desde otras clases; ver nota abajo).
- **Encapsulación**: `Node` y `Player` exponen getters/setters, pero el resto de módulos accede
  directamente a atributos `_privados` (p. ej. `nodo._heuristica`). Es un estilo consistente del
  proyecto; si se refactoriza, conviene unificar el criterio.
- **Markdown en `docs/`**: los diagramas usan [Mermaid](https://mermaid.js.org/), renderizado
  nativamente por GitHub.
- **Experimentos**: cada tanda de partidas se guarda en `resultados/` con un nombre descriptivo
  (p. ej. `resultados1530.txt` = 15 vs 30 segundos) y se resume en
  [`resultados-experimentos.md`](resultados-experimentos.md).

## Cómo ampliar sin romper nada

1. **Nuevo continente del mapa**: descomentar/definir el conjunto en `main.py`, añadir sus nodos y
   aristas en `initialize()`, y registrarlo en `list_cont`.
2. **Nueva regla de combate**: centralo en `player.py` (`tirar_dado`, `tira_dados2`) para que IA y
   humano compartan la misma lógica; `estado.py → State.jugada` la hereda para las simulaciones.
3. **Nueva estrategia de la IA**: modifica primero `estado.py → accion_aleatoria` (política de
   rollout) y `node_tree.py → calculo_ucb` (exploración); la estructura del árbol no necesita
   cambios.
4. **Documentación**: todo documento nuevo en `docs/` y enlázcalo desde `README.md` y desde este
   fichero.
