# <img src="https://julianodb.github.io/SISTEMAS_ELECTRONICOS_PARA_INGENIERIA_BIOMEDICA/img/logo_fing.png?raw=true" align="right" height="45"> Taller de Fabricación 2 de Sistemas Electrónicos
#### Segundo Semestre de 2026

## Objetivo

Cada grupo fabricará **al menos una placa 2 (visualizador) y una placa 3 (fuente de alimentación y configuración)** del amplificador de instrumentación de ganancia programable diseñado durante el semestre. Utilizaremos las **PCB diseñadas en Fusion 360 y recibidas del fabricante**, con los valores de componentes definidos en los Trabajos 1 a 5.

El taller se centrará en identificar los componentes y aprender a soldar los de montaje superficial **por refusión**, según la [introducción de F2](F2_fab_II_intro.md). **Las pruebas de funcionamiento estarán a cargo del profesor.**

## Materiales y equipamiento

- PCB de las placas 2 y 3, stencils y componentes correspondientes, incluidos los LEDs del color del equipo, conectores y jumpers.
- Esquemas, diseños en Fusion 360 y lista de materiales (BOM), con los valores finales de T3, T4 y T5.
- Pasta de soldadura, espátula, pinzas de precisión, lupa y horno de refusión.
- Cautín, estaño, flux, malla desoldadora, alicates y multímetro.

## Fabricación (6 pt)

Trabajen en los mismos grupos de los trabajos del semestre. Distribuyan las tareas para avanzar en ambas placas durante el tiempo disponible.

1. **Identifiquen los componentes antes de soldar.** Relacionen cada referencia del esquema y la serigrafía con el componente físico. Comprueben su valor, encapsulado y orientación, especialmente el pin 1 de los integrados, los terminales de los MOSFET y del regulador y la polaridad de diodos, LEDs y condensadores.
2. **Monten primero los componentes SMD.** Alineen el stencil, apliquen pasta sobre los pads y retiren el stencil. Coloquen los componentes con pinzas y revisen su posición, orientación y los posibles excesos de pasta.
3. **Realicen la refusión** bajo las indicaciones del profesor, con el ciclo térmico adecuado a la pasta y los componentes. Dejen enfriar las placas antes de manipularlas.
4. **Inspeccionen y completen el montaje.** Revisen las soldaduras con aumento y corrijan puentes, terminales sin soldar o componentes desplazados. Suelden con cautín los componentes de agujero pasante y conectores. Identifiquen ambas placas con el color del grupo.
5. **Revisen antes de entregar.** Con la alimentación desconectada, comprueben continuidad y ausencia de cortocircuitos entre los rieles de alimentación. Presenten las placas al profesor para las pruebas y corrijan los defectos de montaje que se detecten.

## Verificación por el profesor

El profesor dispondrá del equipamiento de prueba y verificará:

- **Placa 2:** la respuesta de los LEDs a una señal de entrada positiva y negativa, y la variación de brillo con su amplitud.
- **Placa 3:** la salida regulada de 5 V y el funcionamiento de los jumpers, las señales de configuración y sus LEDs indicadores, según T4 y T5.

**No se solicita informe ni tabla de mediciones.** La evaluación considera el montaje y funcionamiento de **al menos una placa de cada tipo por grupo**. Prioricen completar y corregir estas dos placas; si queda tiempo, avancen en las unidades adicionales del grupo.

## Circuitos y placas

Im?genes exportadas desde Fusion 360. Las vistas TOP y BOTTOM muestran cada placa desde la cara indicada, con sus pistas y referencias de componentes. Utilicen los valores finales de sus trabajos para el montaje.

### Placa 2: visualizador

![Esquem?tico de la placa 2](../img/F2_placa2_sch.png)

| TOP: cara superior | BOTTOM: cara inferior |
|---|---|
| ![Vista TOP de la placa 2](../img/F2_placa2_top.png) | ![Vista BOTTOM de la placa 2](../img/F2_placa2_bottom.png) |

### Placa 3: fuente y configuraci?n

![Esquem?tico de la placa 3](../img/F2_placa3_sch.png)

| TOP: cara superior | BOTTOM: cara inferior |
|---|---|
| ![Vista TOP de la placa 3](../img/F2_placa3_top.png) | ![Vista BOTTOM de la placa 3](../img/F2_placa3_bottom.png) |
