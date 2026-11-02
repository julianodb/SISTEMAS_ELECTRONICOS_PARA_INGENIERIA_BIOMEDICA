<!-- Impresión: papel Carta (Letter), escala 100 %, márgenes de 15 mm, sin encabezados/pies del navegador. -->
# <img src="https://julianodb.github.io/SISTEMAS_ELECTRONICOS_PARA_INGENIERIA_BIOMEDICA/img/logo_fing.png?raw=true" align="right" height="45"> Sistemas Electrónicos 2026/02
## Prueba Escrita 1 — Recuperativa

Nombre: __________________________________________

Puntaje total: 6 pt. Justifique sus respuestas e indique unidades.

1. En las mediciones de señales biomédicas, los cables de los sensores añaden resistencia y pueden captar ruido. Una solución es amplificar en el propio pad (electrodo activo). Para **cada configuración por separado**, calcule la ganancia respecto de $v_S$ y el voltaje de salida. Suponga operación lineal; la resistencia efectiva del cable se ha elegido con fines didácticos. (2 pt)

    - Sensor, cable y carga: $R_S=68\ k\Omega$, $R_c=150\ k\Omega$, $v_S=0.8\ mV$ y $R_L=15\ k\Omega$.
    - Amplificador 1: $R_{i1}=68\ k\Omega$, $R_{o1}=200\ \Omega$, $A_{V_{NL1}}=12$.
    - Amplificador 2: $R_{i2}=680\ k\Omega$, $R_{o2}=150\ \Omega$, $A_{V_{NL2}}=8$.

    1. Configuración 1: cable antes del amplificador 1. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_cable_antes.png" width="430">

       <table width="100%" height="430">
       <tr><td valign="top">&nbsp;</td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Configuración 2: amplificador 1 junto al pad. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_cable_despues.png" width="430">

       <table width="100%" height="765">
       <tr><td valign="top">&nbsp;</td></tr>
       </table>

    <div style="page-break-after: always;"></div>

2. Un sensor entrega $v_E$, una tensión proporcional a la amplitud del ECG del paciente (su envolvente). El circuito mostrado entrega una salida $u$ que permite detectar si ese nivel está por debajo de un umbral. OA1 es ideal y se alimenta entre 0 y $+5\ V$. Considere $R_A=180\ k\Omega$ y $R_B=20\ k\Omega$. (1 pt)


    1. Determine el voltaje de salida $u$ para cada caso independiente: $v_E=0.35\ V$ y $v_E=0.75\ V$. (0,80 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_alarma_deteccion.png" width="350">

       <table width="100%" height="484">
       <tr><td valign="top">&nbsp;</td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Indique qué estado de la salida $u$ señala que la amplitud del ECG está por debajo del umbral. (0,20 pt)

       OA1 es ideal y se alimenta entre 0 y $+5\ V$; $R_A=180\ k\Omega$ y $R_B=20\ k\Omega$. La entrada es $v_E$ y la salida es $u$.

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_alarma_deteccion.png" width="350">

       <table width="100%" height="478">
       <tr><td valign="top">&nbsp;</td></tr>
       </table>

    <div style="page-break-after: always;"></div>

3. El operacional del circuito siguiente es ideal, se alimenta con $+5\ V$ y $-5\ V$ y tiene la entrada no inversora conectada a tierra. Considere $R_1=R_2=6.8\ k\Omega$, $R_3=82\ k\Omega$, $C_1=4.7\ \mu F$ y $C_2=3.3\ nF$. Inicialmente, el circuito está en reposo, con $v_i=0\ V$. En $t=0$ se aplica un escalón de $150\ mV$. (2 pt)

    1. Determine el valor de $v_s$ en estado estacionario. (0,70 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_low_pass_2_poles.png" width="450">

       <table width="100%" height="328">
       <tr><td valign="top">&nbsp;</td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Estime el tiempo transcurrido desde $t=0$ para que $v_s$ alcance el 95 % de su valor en estado estacionario. Justifique la estimación. (1,30 pt)

       Operacional ideal, alimentado con $\pm5\ V$; $R_1=R_2=6.8\ k\Omega$, $R_3=82\ k\Omega$, $C_1=4.7\ \mu F$ y $C_2=3.3\ nF$. El circuito parte del reposo y recibe un escalón de $150\ mV$ en $t=0$.

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_low_pass_2_poles.png" width="450">

       <table width="100%" height="322">
       <tr><td valign="top">&nbsp;</td></tr>
       </table>

    <div style="page-break-after: always;"></div>

4. Las derivaciones estándar de ECG son combinaciones de los voltajes de los electrodos que permiten observar la actividad eléctrica cardíaca desde distintas direcciones. $RA$ = Right Arm (brazo derecho), $LA$ = Left Arm (brazo izquierdo) y $LL$ = Left Leg (pierna izquierda). Con $R=33\ k\Omega$ y un operacional ideal en régimen lineal, obtenga la salida $aVL$ en función de esas entradas. (1 pt)

   <img src="https://julianodb.github.io/electronic_circuits_diagrams/avl.png" width="340">

   <table width="100%" height="530">
   <tr><td valign="top">&nbsp;</td></tr>
   </table>

<div style="page-break-before: always;"></div>

# Fórmulas

Cortocircuito virtual, con realimentación negativa y operación lineal: $V_+=V_-$;

corrientes de entrada de un operacional ideal: $i_+=i_-=0$.

$$ i_C=C\frac{dv_C}{dt} \qquad Z_C(s)=\frac{1}{Cs} $$

$$ H(s)=\frac{V_o(s)}{V_i(s)} \qquad \tau=-\frac{1}{Re\{p\}} $$

Transición de un sistema de primer orden entre estados constantes:

$$ v(t)=V_f+(V_0-V_f)e^{-t/\tau} $$

Respuesta a escalón de un sistema de primer orden, inicialmente en reposo:

| Tiempo | Porcentaje del valor en estado estacionario alcanzado |
| :---: | :---: |
| $\tau$ | 63,2 % |
| $2\tau$ | 86,5 % |
| $3\tau$ | 95,0 % |
| $4\tau$ | 98,2 % |
| $5\tau$ | 99,3 % |
