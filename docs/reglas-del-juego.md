# Reglas del juego

Descripción de las reglas **tal como están implementadas** en el código (algunas difieren del Risk
comercial; se señalan con la nota ▸ *Implementación*).

---

## El mapa

El tablero es un grafo no dirigido de **17 territorios** (IDs 1 a 17) agrupados en 3 continentes:

| Continente | Territorios (ID) | Nº |
|---|---|---|
| África | 1, 2, 3, 4, 5, 6 | 6 |
| Sudamérica | 7, 8, 9, 10 | 4 |
| Europa | 11, 12, 13, 14, 15, 16, 17 | 7 |

Topología (aristas de vecindad definidas en `main.py → initialize`):

```mermaid
graph TD
    subgraph SAF["Sudamérica (7-10)"]
        S7((7))
        S8((8))
        S9((9))
        S10((10))
    end
    subgraph AFR["África (1-6)"]
        A1((1))
        A2((2))
        A3((3))
        A4((4))
        A5((5))
        A6((6))
    end
    subgraph EUR["Europa (11-17)"]
        E11((11))
        E12((12))
        E13((13))
        E14((14))
        E15((15))
        E16((16))
        E17((17))
    end
    A1 --- A2
    A1 --- A5
    A1 --- A6
    A2 --- A3
    A2 --- A4
    A2 --- A5
    A2 --- A6
    A3 --- A5
    A4 --- A6
    A5 --- S8
    A5 --- A15
    A5 --- A17
    A3 --- A15
    S7 --- S8
    S7 --- S9
    S8 --- S9
    S8 --- S10
    S9 --- S10
    E11 --- E12
    E11 --- E13
    E11 --- E14
    E12 --- E14
    E13 --- E14
    E13 --- E15
    E13 --- E16
    E13 --- E17
    E14 --- E16
    E15 --- E16
    E15 --- E17
    E17 --- E11
```

> Los puentes entre continentes son: **5↔8** (África–Sudamérica) y **5↔15 / 5↔17 / 3↔15**
> (África–Europa). Cortar África del resto es, por tanto, muy costoso para ambos jugadores.

Los continentes de **Norteamérica, Asia y Australia** existen como datos comentados en `main.py`
y pueden activarse ampliando el mapa.

## Configuración inicial

- Cada jugador comienza con **10 soldados de reserva**.
- Los soldados se colocan uno a uno en territorios al azar que sean **propios o neutrales**
  (`Player.inicializar_sold_terr`); ningún territorio empieza en poder del adversario.
- Todos los territorios arrancan como **neutrales** (propietario `_num = 0`, 0 soldados) salvo
  los que cada jugador reclame en la repartición inicial.

## Estructura de un turno

1. **Refuerzos de continentes** (`Player.sold_continentes`):
   - Bono = `10 + 5 × (nº de continentes completos)`.
   - Un continente está *completo* cuando el jugador posee **todos** sus territorios.
2. **Colocación de refuerzos**:
   - Humano: ventana gráfica (`put_soldiers_human`), libre entre sus territorios.
   - IA: `put_soldiers_in_territory(total_map, proporcional=True)`.
     - Con `proporcional=True` (valor por defecto): reparto **equitativo** entre los territorios
       con heurística > 0 (los que tienen vecinos enemigos); si no hay ninguno, reparto equitativo
       entre todos sus territorios.
     - Con `proporcional=False`: reparto **proporcional a la heurística** de cada territorio.
3. **Ataque** (obligatoriamente solo entre territorios adyacentes; ver siguiente sección).
   - El ataque **no es obligatorio**: la acción `(0, 0)` ("pasar") existe en la simulación y la IA
     puede elegir no atacar.
4. **Reordenación de tropas**:
   - Humano: ventana gráfica con validación de caminos (`reordenacion_human`).
   - IA: `reordenacion` mueve las tropas (dejando 1 en origen) de los territorios con heurística 0
     hacia el territorio propio de **mayor heurística**, siempre que exista camino.

## Combate

Reglas de dados (`Player.tirar_dado`):

- **Atacante**: tira `min(soldados_ataque, 3)` dados de 6 caras y se queda con el **máximo**.
- **Defensor**: tira `min(soldados_defensa, 2)` dados de 6 caras y se queda con el **máximo**.
- El ataque tiene éxito si `máximo_atacante > máximo_defensor` (en empate gana el defensor).

▸ *Implementación*: en el Risk comercial el atacante tira hasta 3 dados y el defensor hasta 2, y
se comparan por parejas; aquí se compara solo el **máximo** de cada tirada, lo que hace la
resolución más binaria.

Resolución del ataque (`Player.tira_dados2` en la partida real, `tira_dados` en simulación;
ambas son funcionalmente equivalentes):

| Situación | Resultado |
|---|---|
| Atacar con 1 solo soldado | No permitido (el territorio debe tener ≥ 2). |
| Objetivo **neutral** | Conquestación automática, sin dados: la guarnición pasa a ser ≈ la mitad del ejército atacante y el atacante conserva el resto. |
| Ataque **exitoso** y atacante ≥ defensor | El territorio cambia de propietario; el atacante deja ≈ la mitad de sus tropas como guarnición. |
| Ataque **exitoso** pero atacante < defensor | El defensor pierde `|atacantes − defensores|` soldados (mínimo 1) pero **conserva** el territorio. |
| Ataque **fallido** | El atacante pierde `atacantes − defensores` soldados (mínimo 1) y el defensor conserva el suyo. |

Cada vez que cambia el propietario de un territorio (o al final del turno de la IA) se recalculan
las heurísticas (`Node.create_heuristica`, `Player.actualizar_heur`).

## Heurística del territorio (BSR normalizada)

Cada territorio propio calcula una **heurística** que mide su relevancia relativa:

1. `BSR = (suma de soldados enemigos adyacentes) / (soldados propios)`.
2. La heurística del territorio es su `BSR` normalizado respecto a la suma de `BSR` de todos los
   territorios que posee el mismo jugador.
3. Casos especiales: territorio con únicos vecinos neutrales → heurística 1; sin vecinos
   relevantes → 0.

Usos:

- **IA – selección de objetivos**: solo se consideran atacables los territorios con heurística > 0
  y más de 1 soldado (`State.acciones_posibles`).
- **IA – colocación de refuerzos**: los territorios con heurística > 0 reciben el reparto.
- **IA – reordenación**: los territorios con heurística 0 se vacían hacia el de mayor heurística.

## Victoria

Gana el jugador que **elimina por completo** a su oponente (se queda sin territorios).
El bucle principal de `main.py` y `State.winner()` comprueban esa condición tras cada acción.
