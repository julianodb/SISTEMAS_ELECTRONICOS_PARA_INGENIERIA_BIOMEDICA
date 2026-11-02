<!-- Impresión: papel Carta (Letter), escala 100 %, márgenes de 15 mm, sin encabezados/pies del navegador. -->
# <img src="https://julianodb.github.io/SISTEMAS_ELECTRONICOS_PARA_INGENIERIA_BIOMEDICA/img/logo_fing.png?raw=true" align="right" height="45"> Sistemas Electrónicos 2026/02
## Prueba Escrita 1 — Recuperativa — Pauta

Nombre: __________________________________________

Puntaje total: 6 pt. Justifique sus respuestas e indique unidades.

1. Un equipo de adquisición dispone de tres amplificadores para amplificar la señal de un sensor. Se desea comparar los órdenes **1, 2, 3** y **3, 2, 1**. Para **cada configuración por separado**, calcule la ganancia respecto de $v_S$ y el voltaje de salida. Determine cuál de los dos órdenes permite obtener mayor amplificación. Suponga operación lineal. (2 pt)

    - Sensor y carga: $R_S=68\ k\Omega$, $v_S=0.8\ mV$ y $R_L=10\ k\Omega$.
    - Amplificador 1: $R_{i1}=22\ k\Omega$, $R_{o1}=100\ \Omega$, $A_{V_{NL1}}=12$.
    - Amplificador 2: $R_{i2}=100\ k\Omega$, $R_{o2}=1\ k\Omega$, $A_{V_{NL2}}=8$.
    - Amplificador 3: $R_{i3}=1\ M\Omega$, $R_{o3}=10\ k\Omega$, $A_{V_{NL3}}=6$.

    1. Configuración 1: orden 1, 2, 3 desde el sensor hacia la carga. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_rec_amplificadores_123.png" width="550">

       <table width="100%" height="387">
       <tr><td valign="top">Cada interfaz introduce un divisor de tensión. Con resistencias expresadas en kΩ:<br>$G_{123}=12\cdot8\cdot6\,\frac{22}{68+22}\,\frac{100}{0.1+100}\,\frac{1000}{1+1000}\,\frac{10}{10+10}$. <b>(+0,60 pt: 0,15 por cada divisor con las ganancias)</b><br>$G_{123}\approx 70.26\ V/V$. <b>(+0,25 pt)</b><br>$v_o=G_{123}v_S\approx 56.21\ mV$. <b>(+0,15 pt)</b></td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Configuración 2: orden 3, 2, 1 desde el sensor hacia la carga. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_rec_amplificadores_321.png" width="550">

       <table width="100%" height="744">
       <tr><td valign="top">Con el orden 3, 2, 1 cambian todos los divisores de tensión:<br>$G_{321}=6\cdot8\cdot12\,\frac{1000}{68+1000}\,\frac{100}{10+100}\,\frac{22}{1+22}\,\frac{10}{0.1+10}$. <b>(+0,60 pt: 0,15 por cada divisor con las ganancias)</b><br>$G_{321}\approx 464.34\ V/V$. El orden 3, 2, 1 amplifica más: presenta mayor resistencia de entrada al sensor y menor resistencia de salida a la carga. <b>(+0,25 pt)</b><br>$v_o=G_{321}v_S\approx 371.47\ mV$. <b>(+0,15 pt)</b></td></tr>
       </table>

    <div style="page-break-after: always;"></div>

2. Un sensor entrega $v_E$, una tensión proporcional a la amplitud del ECG del paciente (su envolvente). El circuito mostrado entrega una salida $u$ que permite detectar si ese nivel está por debajo de un umbral. OA1 es ideal y se alimenta entre 0 y $+5\ V$. Considere $R_A=180\ k\Omega$ y $R_B=20\ k\Omega$. (1 pt)


    1. Determine el voltaje de salida $u$ para cada caso independiente: $v_E=0.35\ V$ y $v_E=0.75\ V$. (0,80 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_rec_comparador_inversor.png" width="350">

       <table width="100%" height="484">
       <tr><td valign="top">La entrada ideal no consume corriente: $V_{ref}=5\frac{R_B}{R_A+R_B}$. <b>(+0,20 pt)</b><br>$V_{ref}=5\frac{20}{180+20}=0.50\ V$. <b>(+0,10 pt)</b><br>La señal está en la entrada inversora y OA1 no tiene realimentación negativa. Para $v_E=0.35\ V$, $V_+=0.50\ V\gt V_-$: la salida alcanza el riel superior. <b>(+0,15 pt)</b> Así, $u=5\ V$. <b>(+0,10 pt)</b><br>Para $v_E=0.75\ V$, $V_+\lt V_-$: la salida alcanza el riel inferior. <b>(+0,15 pt)</b> Así, $u=0\ V$. <b>(+0,10 pt)</b></td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Indique qué estado de la salida $u$ señala que la amplitud del ECG está por debajo del umbral. (0,20 pt)

       OA1 es ideal y se alimenta entre 0 y $+5\ V$; $R_A=180\ k\Omega$ y $R_B=20\ k\Omega$. La entrada es $v_E$ y la salida es $u$.

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_rec_comparador_inversor.png" width="350">

       <table width="100%" height="478">
       <tr><td valign="top">El estado alto, $u=5\ V$, señala una amplitud inferior al umbral. <b>(+0,10 pt)</b><br>Si $v_E\lt V_{ref}$, la entrada inversora queda a menor tensión que la no inversora y la salida alcanza el riel superior. <b>(+0,10 pt)</b></td></tr>
       </table>

    <div style="page-break-after: always;"></div>

3. El operacional del circuito siguiente es ideal, se alimenta con $+5\ V$ y $-5\ V$ y tiene la entrada no inversora conectada a tierra. Considere $R_1=R_2=6.8\ k\Omega$, $R_3=82\ k\Omega$, $C_1=4.7\ \mu F$ y $C_2=3.3\ nF$. Inicialmente, el circuito está en reposo, con $v_i=0\ V$. En $t=0$ se aplica un escalón de $150\ mV$. (2 pt)

    1. Determine el valor de $v_s$ en estado estacionario. (0,70 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_rec_pasabanda_dos_polos.png" width="450">

       <table width="100%" height="523">
       <tr><td valign="top">En estado estacionario, $C_1$ y $C_2$ son circuitos abiertos. $C_1$, ahora en serie con la entrada, impide el paso de corriente continua desde $v_i$. Con $R_1$ a tierra y $V_-=0$, resulta $V_x=0$. No fluye corriente por $R_2$ ni por la entrada del operacional; por LKC tampoco fluye corriente por $R_3$. Por tanto, $v_s(\infty)=0\ V$. <b>(+0,70 pt)</b></td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Estime cuánto tiempo transcurre desde que $|v_s|$ alcanza su máximo hasta que disminuye al 5 % de esa magnitud máxima. Justifique la estimación. (1,30 pt)

       Operacional ideal, alimentado con $\pm5\ V$; $R_1=R_2=6.8\ k\Omega$, $R_3=82\ k\Omega$, $C_1=4.7\ \mu F$ y $C_2=3.3\ nF$. El circuito parte del reposo y recibe un escalón de $150\ mV$ en $t=0$.

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/P1_rec_pasabanda_dos_polos.png" width="450">

       <table width="100%" height="517">
       <tr><td valign="top">$V_x$: unión de $C_1$, $R_1$, $R_2$; $V_-=0$, $i_-=0$. Condiciones iniciales nulas.<br>LKC en $V_x$: $sC_1(V_x-V_i)+\frac{V_x}{R_1}+\frac{V_x}{R_2}=0$.<br>LKC en la entrada inversora: $-\frac{V_x}{R_2}-(\frac{1}{R_3}+sC_2)V_s=0$; así, $V_x=-\frac{R_2}{R_3}(1+sR_3C_2)V_s$.<br>Al eliminar $V_x$: $H(s)=\frac{-R_3R_1C_1s}{(R_1+R_2+sR_1R_2C_1)(1+sR_3C_2)}$.<br>Numéricamente, $H(s)=\frac{-12.05882\,(0.01598s)}{(1+0.01598s)(1+0.0002706s)}$. <b>(+0,50 pt)</b><br>Los polos dan $\tau_1=15.98\ ms$ y $\tau_2=0.2706\ ms$; $\tau_1/\tau_2\approx59.1$. Tras el breve transitorio rápido, domina el decaimiento con $\tau_1$. Un 5 % remanente corresponde aproximadamente a $3\tau_1$: desde el máximo, $\Delta t\approx47.94\ ms\approx48\ ms$. <b>(+0,80 pt)</b></td></tr>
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
