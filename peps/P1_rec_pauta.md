<!-- Impresión: papel Carta (Letter), escala 100 %, márgenes de 15 mm, sin encabezados/pies del navegador. -->
# <img src="https://julianodb.github.io/SISTEMAS_ELECTRONICOS_PARA_INGENIERIA_BIOMEDICA/img/logo_fing.png?raw=true" align="right" height="45"> Sistemas Electrónicos 2026/02
## Prueba Escrita 1 — Recuperativa — Pauta

Nombre: __________________________________________

Puntaje total: 6 pt. Justifique sus respuestas e indique unidades.

1. En las mediciones de señales biomédicas, los cables de los sensores añaden resistencia y pueden captar ruido. Una solución es amplificar en el propio pad (electrodo activo). Para **cada configuración por separado**, calcule la ganancia respecto de $v_S$ y el voltaje de salida. Suponga operación lineal; la resistencia efectiva del cable se ha elegido con fines didácticos. (2 pt)

    - Sensor, cable y carga: $R_S=68\ k\Omega$, $R_c=150\ k\Omega$, $v_S=0.8\ mV$ y $R_L=15\ k\Omega$.
    - Amplificador 1: $R_{i1}=68\ k\Omega$, $R_{o1}=200\ \Omega$, $A_{V_{NL1}}=12$.
    - Amplificador 2: $R_{i2}=680\ k\Omega$, $R_{o2}=150\ \Omega$, $A_{V_{NL2}}=8$.

    1. Configuración 1: cable antes del amplificador 1. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_cable_antes.png" width="430">

       <table width="100%" height="430">
       <tr><td valign="top">El cable se suma a la resistencia de la fuente antes de la primera etapa. $G_1=\frac{R_{i1}}{R_S+R_c+R_{i1}}A_{V_{NL1}}\frac{R_{i2}}{R_{o1}+R_{i2}}A_{V_{NL2}}\frac{R_L}{R_{o2}+R_L}$. <b>(+0,60 pt: 0,20 por cada divisor combinado con las ganancias)</b><br>$G_1=\frac{68}{68+150+68}\,12\,\frac{680}{0.2+680}\,8\,\frac{15}{0.15+15}\approx 22.59\ V/V$. Las resistencias se expresan en kΩ. <b>(+0,25 pt)</b><br>$v_o=G_1v_S\approx 18.07\ mV$. <b>(+0,15 pt)</b></td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Configuración 2: amplificador 1 junto al pad. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_cable_despues.png" width="430">

       <table width="100%" height="765">
       <tr><td valign="top">El cable se suma a $R_{o1}$ entre etapas. $G_2=\frac{R_{i1}}{R_S+R_{i1}}A_{V_{NL1}}\frac{R_{i2}}{R_{o1}+R_c+R_{i2}}A_{V_{NL2}}\frac{R_L}{R_{o2}+R_L}$. <b>(+0,60 pt: 0,20 por cada divisor combinado con las ganancias)</b><br>$G_2=\frac{68}{68+68}\,12\,\frac{680}{0.2+150+680}\,8\,\frac{15}{0.15+15}\approx 38.93\ V/V$. Las resistencias se expresan en kΩ. <b>(+0,25 pt)</b><br>$v_o=G_2v_S\approx 31.14\ mV$. <b>(+0,15 pt)</b></td></tr>
       </table>

    <div style="page-break-after: always;"></div>

2. Un sensor entrega $v_E$, una tensión proporcional a la amplitud del ECG del paciente (su envolvente). El circuito mostrado entrega una salida $u$ que permite detectar si ese nivel está por debajo de un umbral. OA1 es ideal y se alimenta entre 0 y $+5\ V$. Considere $R_A=180\ k\Omega$ y $R_B=20\ k\Omega$. (1 pt)


    1. Determine el voltaje de salida $u$ para cada caso independiente: $v_E=0.35\ V$ y $v_E=0.75\ V$. (0,80 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_alarma_deteccion.png" width="350">

       <table width="100%" height="484">
       <tr><td valign="top">El divisor no está cargado porque la entrada ideal no consume corriente: $V_{ref}=5\frac{R_B}{R_A+R_B}$. <b>(+0,20 pt)</b><br>$V_{ref}=5\frac{20}{180+20}=0.50\ V$. <b>(+0,10 pt)</b><br>OA1 no tiene realimentación negativa. Para $v_E=0.35\ V$, $V_+\lt V_-$ y la salida alcanza el riel inferior. <b>(+0,15 pt)</b> Por tanto, $u=0\ V$. <b>(+0,10 pt)</b><br>Para $v_E=0.75\ V$, $V_+\gt V_-$ y la salida alcanza el riel superior. <b>(+0,15 pt)</b> Por tanto, $u=5\ V$. <b>(+0,10 pt)</b></td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Indique qué estado de la salida $u$ señala que la amplitud del ECG está por debajo del umbral. (0,20 pt)

       OA1 es ideal y se alimenta entre 0 y $+5\ V$; $R_A=180\ k\Omega$ y $R_B=20\ k\Omega$. La entrada es $v_E$ y la salida es $u$.

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_alarma_deteccion.png" width="350">

       <table width="100%" height="478">
       <tr><td valign="top">El estado bajo, $u=0\ V$, señala una amplitud inferior al umbral. <b>(+0,10 pt)</b><br>Si $v_E\lt V_{ref}$, la entrada no inversora queda a menor tensión que la inversora y la salida alcanza el riel inferior. <b>(+0,10 pt)</b></td></tr>
       </table>

    <div style="page-break-after: always;"></div>

3. El operacional del circuito siguiente es ideal, se alimenta con $+5\ V$ y $-5\ V$ y tiene la entrada no inversora conectada a tierra. Considere $R_1=R_2=6.8\ k\Omega$, $R_3=82\ k\Omega$, $C_1=4.7\ \mu F$ y $C_2=3.3\ nF$. Inicialmente, el circuito está en reposo, con $v_i=0\ V$. En $t=0$ se aplica un escalón de $150\ mV$. (2 pt)

    1. Determine el valor de $v_s$ en estado estacionario. (0,70 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_low_pass_2_poles.png" width="450">

       <table width="100%" height="328">
       <tr><td valign="top">En DC los capacitores son circuitos abiertos y $V_-=V_+=0$. Por tanto, $i=\frac{150\ mV}{R_1+R_2}$ y $v_s(\infty)=-R_3i=-\frac{82}{6.8+6.8}\,150\ mV\approx-0.904\ V$, dentro de los rieles de alimentación. <b>(+0,70 pt)</b></td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Estime el tiempo transcurrido desde $t=0$ para que $v_s$ alcance el 95 % de su valor en estado estacionario. Justifique la estimación. (1,30 pt)

       Operacional ideal, alimentado con $\pm5\ V$; $R_1=R_2=6.8\ k\Omega$, $R_3=82\ k\Omega$, $C_1=4.7\ \mu F$ y $C_2=3.3\ nF$. El circuito parte del reposo y recibe un escalón de $150\ mV$ en $t=0$.

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_low_pass_2_poles.png" width="450">

       <table width="100%" height="322">
       <tr><td valign="top">$V_x$: nodo común a $R_1$, $R_2$, $C_1$; $V_-=0$, $i_-=0$. Condiciones iniciales nulas.<br>LKC en $V_x$: $\frac{V_x-V_i}{R_1}+sC_1V_x+\frac{V_x}{R_2}=0$, luego $V_i=(1+\frac{R_1}{R_2}+sR_1C_1)V_x$.<br>LKC en la entrada inversora: $-\frac{V_x}{R_2}-\frac{V_s}{R_3}-sC_2V_s=0$, luego $V_x=-\frac{R_2}{R_3}(1+sR_3C_2)V_s$.<br>Al sustituir: $V_i=-\frac{R_1+R_2+sR_1R_2C_1}{R_3}(1+sR_3C_2)V_s$.<br>Así, $H(s)=-\frac{R_3}{(R_1+R_2+sR_1R_2C_1)(1+sR_3C_2)}=\frac{-6.02941}{(1+0.01598s)(1+0.0002706s)}$. <b>(+0,50 pt)</b><br>Los polos dan $\tau_1=15.98\ ms$ y $\tau_2=0.2706\ ms$. Como $\tau_1/\tau_2\approx59.1$, domina $\tau_1$. Con el formulario, $t_{95}\approx3\tau_1=47.94\ ms\approx48\ ms$ (aproximación por polo dominante). <b>(+0,80 pt)</b></td></tr>
       </table>

    <div style="page-break-after: always;"></div>

4. Las derivaciones estándar de ECG son combinaciones de los voltajes de los electrodos que permiten observar la actividad eléctrica cardíaca desde distintas direcciones. $RA$ = Right Arm (brazo derecho), $LA$ = Left Arm (brazo izquierdo) y $LL$ = Left Leg (pierna izquierda). Con $R=33\ k\Omega$ y un operacional ideal en régimen lineal, obtenga la salida $aVL$ en función de esas entradas. (1 pt)

   <img src="https://julianodb.github.io/electronic_circuits_diagrams/avl.png" width="340">

   <table width="100%" height="530">
   <tr><td valign="top">El divisor de la entrada no inversora da $V_+=LA/2$. Por realimentación negativa, $V_-=V_+$. <b>(+0,25 pt)</b><br>LKC en la entrada inversora: $\frac{RA-V_-}{2R}+\frac{LL-V_-}{2R}=\frac{V_--aVL}{R}$. <b>(+0,35 pt)</b><br>Entonces $RA+LL+2aVL=4V_-=2LA$ y $aVL=LA-\frac{RA+LL}{2}$. <b>(+0,25 pt)</b><br>La expresión coincide con la derivación estándar aVL, con ganancia unitaria respecto de esa combinación de entradas. <b>(+0,15 pt)</b></td></tr>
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

<div style="page-break-before: always;"></div>

### Instrucciones para asignación de notas:

A pesar de que la guía muestra una forma de resolver los ejercicios correctamente, también se aceptan formas alternativas que lleguen al resultado correcto. En dicho caso, la puntuación parcial tiene que ser adaptada.

En general, por errores de cálculo se descuenta 0.05pt, y por errores conceptuales o en la aplicación de fórmulas 0.1pt.

Cuando hay errores de cálculo o en la aplicación de fórmulas, primero se revisa si al corregirlos se obtendría la respuesta correcta. En dicho caso, solamente se asigna la nota máxima apenas descontando cada error de cálculo / fórmula.

En caso contrario, o cuando hay errores conceptuales, o para respuestas incompletas, se parte de una base de cero puntos y se van sumando las puntuaciones parciales conforme la pauta. También se descuentan errores de cálculo o fórmula, pero nunca de tal forma que una nota parcial se vuelva negativa. Tampoco se descuenta por el mismo error más de una vez.

En ciertos casos un paso intermediario está incorrecto pero un paso posterior se realizó correctamente (por ejemplo, se calculó un valor de frecuencia en radianos por segundo de forma incorrecta, pero se transformó el valor a Hz de forma correcta). En dichos casos, se suma la nota de los pasos posteriores.

En la pauta, los números entre paréntesis con un signo de + son la puntuación parcial. Por ejemplo, (+0.1pt) indica que haber desarrollado el paso entre la última puntuación parcial y el (+0.1pt) vale 0.1 puntos. En algunas preguntas la puntuación parcial está después de la descripción de un “Paso” de la respuesta, en dicho caso la puntuación parcial aplica a haber realizado el paso completo que se describe en las líneas siguientes.
