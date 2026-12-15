# Resultados de experimentos

Registro de las partidas de evaluación guardadas en [`resultados/`](../resultados/).
Los valores se transcriben **tal y como están anotados** en cada fichero (el contenido es
manual, sin formato fijo); las secuencias de letras `A`/`B` son el log bruto de victorias
por partida de cada tanda.

> Convención de nombres: el nombre del fichero indica la configuración comparada
> (p. ej. `resultados1530.txt` → 15 vs 30 segundos; `resultadosprop15.txt` → colocación
> proporcional vs no proporcional, tanda de 15).

---

## Resumen

| Fichero | Configuración (según etiqueta del fichero) | Jugador 1 | Jugador 2 |
|---|---|---:|---:|
| `resultados.txt` | Turnos de 15 s: proporcional vs no proporcional | 7 | 4 |
| `resultados.txt` | 15 s vs 30 s | 7 | 6 |
| `resultados1530.txt` | 15 s vs 30 s (tanda 1) | 5 | 6 |
| `resultados1530.txt` | 15 s vs 30 s (tanda 2) | 4 | 7 |
| `resultados1545.txt` | 15 s vs 45 s (tanda 1) | 5 | 6 |
| `resultados1545.txt` | 15 s vs 45 s (tanda 2) | 6 | 5 |
| `resultados3045.txt` | 30 s vs 45 s | 6 | 5 |
| `resultadosprop15.txt` | proporcional vs no proporcional | 8 | 3 |
| `resultadosprop30.txt` | proporcional vs no proporcional | 10 | 1 |

## Detalle por fichero

### `resultados.txt`
Contiene dos tandas:
1. *Turnos de 15 segundos* — colocación **proporcional** (J1) vs **no proporcional** (J2): 7 – 4.
2. *Turnos* — 15 segundos (J1) vs 30 segundos (J2): 7 – 6.

### `resultados1530.txt`
Dos tandas de 15 s (J1) vs 30 s (J2): 5 – 6 y 4 – 7.
Log bruto de una de las tandas: `AABABBBABBB`.

### `resultados1545.txt`
Dos tandas de 15 s (J1) vs 45 s (J2): 5 – 6 y 6 – 5.
Log bruto: `ABABBAABABA`.

### `resultados3045.txt`
Una tanda de 30 s (J1) vs 45 s (J2): 6 – 5.

### `resultadosprop15.txt`
Una tanda de colocación proporcional (J1) vs no proporcional (J2): 8 – 3.
Log bruto: `AABBAABAAAA` (coincide con los totales: 8 A, 3 B).

### `resultadosprop30.txt`
Una tanda de colocación proporcional (J1) vs no proporcional (J2): 10 – 1.
Log bruto: `AAAABAAAAAA` (10 A, 1 B).

---

## Observaciones generales

- En las tandas comparando **tiempo de búsqueda** (15/30/45 s) los resultados son ajustados;
  no se observa una superioridad clara y consistente de un lado con los ficheros actuales.
- En las tandas comparando **colocación proporcional vs no proporcional**, la variante
  etiquetada como *proporcional* para el Jugador 1 gana de forma amplia (8–3 y 10–1).
  Ojo: los ficheros no registran qué variante usó exactamente cada jugador en cada tanda;
  si se van a sacar conclusiones formales, conviene anotar la configuración completa
  (quién juega contra quién, semilla, número de partidas) en el propio fichero.

## Cómo registrar un nuevo experimento

1. Juega la tanda y anota en `resultados/` un fichero con nombre descriptivo
   (`resultados<config>.txt`, p. ej. `resultados6090.txt`).
2. Formato sugerido (libre, pero mantenlo legible):
   ```
   ----<configuración>----
   Jugador uno ha ganado (<config J1>): N
   Jugador dos ha ganado (<config J2>): M
   <log bruto A/B si se registró>
   ```
3. Añade una fila a la tabla [Resumen](#resumen) de este documento y, si el hallazgo es
   relevante, coméntalo en [Observaciones generales](#observaciones-generales).
