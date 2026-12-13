<!-- Impresión: papel Carta (Letter), escala 100 %, márgenes de 15 mm, sin encabezados/pies del navegador. -->
# <img src="https://julianodb.github.io/SISTEMAS_ELECTRONICOS_PARA_INGENIERIA_BIOMEDICA/img/logo_fing.png?raw=true" align="right" height="45"> Sistemas Electrónicos 2026/02
## Prueba Escrita 2 — Pauta

Nombre: __________________________________________

Justifique sus respuestas e indique unidades.

1. Resuelva el circuito para **cada caso por separado**: indique los voltajes de los nodos respecto de tierra y las corrientes por los diodos y las resistencias, señalando sus sentidos. (2 pt)

    1. Considere $V_{CC}=12\ V$, $R_6=3.3\ k\Omega$, $R_7=4.7\ k\Omega$, $R_8=2.2\ k\Omega$, $V_F=0.7\ V$ para ambos diodos y $V_Z=3.3\ V$. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/battery_diode_zener_3R_alt.png" width="280">

       <table width="100%" height="415">
       <tr><td valign="top">Sean $V_x$ el nodo entre $D_3$, $R_6$ y $R_7$, y $V_y$ el nodo entre $R_8$, $R_7$ y el zener. Con $D_3$ en directa y el zener en ruptura, $V_x=12-0.7=11.30\ V$ y $V_y=3.30\ V$. Alimentación y tierra están a $12\ V$ y $0\ V$. <b>(+0,25 pt)</b><br>$I_{R_6}=\frac{11.3}{3.3\ k\Omega}=3.424\ mA$, desde $V_x$ hacia tierra; $I_{R_7}=\frac{11.3-3.3}{4.7\ k\Omega}=1.702\ mA$, desde $V_x$ hacia $V_y$; $I_{R_8}=\frac{12-3.3}{2.2\ k\Omega}=3.955\ mA$, desde la alimentación hacia $V_y$. <b>(+0,30 pt: 0,10 por cada corriente con su sentido)</b><br>Por LKC en $V_y$, $I_Z=I_{R_8}+I_{R_7}=5.657\ mA$, desde $V_y$ hacia tierra (cátodo a ánodo). <b>(+0,20 pt)</b><br>Por LKC en $V_x$, $I_{D_3}=I_{R_6}+I_{R_7}=5.126\ mA$, desde la alimentación hacia $V_x$. Las corrientes de diodo confirman los estados supuestos. <b>(+0,25 pt)</b></td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Resuelva nuevamente el circuito, ahora con $V_{CC}=3\ V$. Este caso es independiente del anterior. Use $R_6=3.3\ k\Omega$, $R_7=4.7\ k\Omega$, $R_8=2.2\ k\Omega$, $V_F=0.7\ V$ para ambos diodos y $V_Z=3.3\ V$. Indique los voltajes de los nodos y las corrientes con sus sentidos. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/battery_diode_zener_3R_alt.png" width="280">

       <table width="100%" height="618">
       <tr><td valign="top">El zener está bloqueado y $D_3$ conduce en directa. Así, $V_x=3-0.7=2.30\ V$. Por LKC en $V_y$, $\frac{3-V_y}{R_8}=\frac{V_y-2.3}{R_7}$; luego $V_y=\frac{3R_7+2.3R_8}{R_7+R_8}=2.777\ V$. Alimentación y tierra están a $3\ V$ y $0\ V$. <b>(+0,30 pt)</b><br>$I_{R_6}=\frac{2.3}{3.3\ k\Omega}=0.697\ mA$, desde $V_x$ hacia tierra; $I_{R_8}=\frac{3-2.3}{(2.2+4.7)\ k\Omega}=0.1014\ mA$, desde la alimentación hacia $V_y$; $I_{R_7}=0.1014\ mA$, desde $V_y$ hacia $V_x$. <b>(+0,30 pt: 0,10 por cada corriente con su sentido)</b><br>$I_Z=0$: su voltaje ánodo-cátodo es $-V_y=-2.777\ V$, entre $-3.3\ V$ y $0.7\ V$. <b>(+0,20 pt)</b><br>Por LKC en $V_x$, $I_{D_3}=I_{R_6}-I_{R_7}=0.5955\ mA$, desde la alimentación hacia $V_x$, consistente con conducción en directa. <b>(+0,20 pt)</b></td></tr>
       </table>

    <div style="page-break-after: always;"></div>

2. Un indicador luminoso se controla mediante el circuito siguiente, alimentado con $5\ V$. El LED tiene una caída constante $V_F=2.0\ V$ y $R_1=150\ \Omega$. El NMOS tiene $V_{GS(th)}=1.5\ V$, $k=0.020\ A/V^2$ y $R_{DS(on)}=4\ \Omega$. La fuente que impone $v_i$ es ideal y la corriente de compuerta es nula.

    Determine la corriente por el LED para cada caso independiente: $v_i=1\ V$, $v_i=2\ V$ y $v_i=5\ V$. Justifique la región de operación utilizada en cada caso. (2 pt)

    <img src="https://julianodb.github.io/electronic_circuits_diagrams/resistance_led_mosfet_2.png" width="175">

    <table width="100%" height="334">
    <tr><td valign="top">La fuente está a tierra y la corriente de compuerta es nula: $V_{GS}=v_i$ e $I_{LED}=I_D$.<br>Para $v_i=1\ V$, $V_{GS}\lt1.5\ V$: el NMOS está en corte y $I_{LED}=0$. <b>(+0,50 pt)</b><br>Para $v_i=2\ V$ (véase la nota al corrector), suponiendo saturación: $I_D=0.020(2-1.5)^2=5.00\ mA$. <b>(+0,40 pt)</b><br>$V_{DS}=5-2-150(0.005)=2.25\ V\gt V_{GS}-V_{GS(th)}=0.50\ V$. Se confirma saturación y $I_{LED}=5.00\ mA$. <b>(+0,35 pt)</b><br>Para $v_i=5\ V$, suponiendo triodo: $I_D=\frac{5-2}{150+4}=19.48\ mA$. <b>(+0,40 pt)</b><br>$V_{DS}=4(0.01948)=0.0779\ V\lt5-1.5=3.50\ V$. Se confirma triodo y $I_{LED}=19.48\ mA$. <b>(+0,35 pt)</b></td></tr>
    </table>

    <div style="page-break-after: always;"></div>

3. El circuito siguiente se alimenta con $10\ V$. Considere $R_1=3.3\ k\Omega$, $R_2=10\ k\Omega$ y $C_1=10\ \mu F$. El NMOS está polarizado en saturación. Sus valores de polarización en **corriente continua (DC)**, en ausencia de señal alterna, son $I_{D,Q}=2\ mA$ y $V_{GS,Q}=3.4\ V$. Sus parámetros son $V_{GS(th)}=1.4\ V$ y $k=0.50\ mA/V^2$.

    **Se cumple la condición de pequeñas señales.** En la frecuencia de trabajo, considere $C_1$ un cortocircuito para la señal alterna y use el modelo de pequeñas señales visto en clases. Incluya la corriente que circula por $R_2$.

    Estime la amplitud pico de la componente alterna de $v_o$ cuando $v_i(t)=20\sin(2\pi\,1000t)\ mV$, con $t$ en segundos. (1 pt)

    <img src="https://julianodb.github.io/electronic_circuits_diagrams/mosfet_amplifier.png" width="300">

    <table width="100%" height="382">
    <tr><td valign="top">Para señal alterna, la alimentación constante equivale a tierra y $C_1$ es un corto. La fuente del NMOS está a tierra; por tanto, $\Delta V_{GS}=\Delta v_i$. <b>(+0,20 pt)</b><br>$g_m=2k(V_{GS,Q}-V_{GS(th)})=2(0.50)(3.4-1.4)=2.00\ mA/V=2.00\ mS$. <b>(+0,20 pt)</b><br>La corriente por $R_2$ se incluye en LKC del drenador: $\frac{\Delta v_o}{R_1}+\frac{\Delta v_o-\Delta v_i}{R_2}+g_m\Delta v_i=0$. <b>(+0,35 pt)</b><br>Al despejar, $A_V=\frac{1/R_2-g_m}{1/R_1+1/R_2}=\frac{0.100-2.000}{0.30303+0.100}\approx-4.71\ V/V$. Las conductancias se expresan en mS. <b>(+0,15 pt)</b><br>La amplitud pico de entrada es $20\ mV$, de modo que la amplitud pico de la componente alterna de salida es $\widehat v_o=|A_V|\,20\ mV\approx94.3\ mV$. <b>(+0,10 pt)</b> Esta oscilación se superpone al nivel de corriente continua de salida, $V_{o,Q}=10-R_1I_{D,Q}=3.4\ V$.</td></tr>
    </table>

    <div style="page-break-after: always;"></div>

4. Un LDO comercial recibe $v_i=9\ V$ y mantiene una salida regulada $v_o=5\ V$. Además de la corriente entregada a la carga, consume desde la entrada una corriente de polarización constante $I_B=2\ mA$, que incluye el consumo de sus circuitos internos de referencia y control.

    Calcule la eficiencia del LDO para cada caso independiente: una corriente de carga de $100\ mA$ y una de $2\ mA$. En ambos casos, suponga que el LDO mantiene la regulación y que no hay otros consumos externos. (1 pt)

    <table width="100%" height="684">
    <tr><td valign="top">La corriente tomada de la fuente es $I_{\mathrm{entrada}}=I_L+I_B$. Por tanto, $P_{\mathrm{entrada}}=v_i(I_L+I_B)$ y $P_{\mathrm{carga}}=v_oI_L$. <b>(+0,20 pt)</b><br>Para $I_L=100\ mA$: $P_{\mathrm{carga}}=5(0.100)=0.500\ W$ y $P_{\mathrm{entrada}}=9(0.100+0.002)=0.918\ W$; $\eta=\frac{0.500}{0.918}=0.5447\approx54.47\ \%$. <b>(+0,40 pt)</b><br>Para $I_L=2\ mA$: $P_{\mathrm{carga}}=5(0.002)=0.010\ W$ y $P_{\mathrm{entrada}}=9(0.002+0.002)=0.036\ W$; $\eta=\frac{0.010}{0.036}=0.2778\approx27.78\ \%$. <b>(+0,40 pt)</b></td></tr>
    </table>

<div style="page-break-before: always;"></div>

# Fórmulas

Modelo de caída constante, con $V_D=V_A-V_K$:

- Diodo en directa: $V_D=V_F$, $I_D\geq0$; bloqueado: $I_D=0$.
- Zener en ruptura: $V_D=-V_Z$, $I_D\leq0$.
- Zener bloqueado: $-V_Z<V_D<V_F$.

NMOS de enriquecimiento, con $I_G=0$:

| Región | Condición | Modelo |
| :--- | :--- | :--- |
| Corte | $V_{GS}<V_{GS(th)}$ | $I_D=0$ |
| Triodo | $V_{GS}>V_{GS(th)}$, $0\leq V_{DS}<V_{GS}-V_{GS(th)}$ | $V_{DS}=R_{DS(on)}I_D$ |
| Saturación | $V_{GS}>V_{GS(th)}$, $V_{DS}\geq V_{GS}-V_{GS(th)}$ | $I_D=k(V_{GS}-V_{GS(th)})^2$ |

$$ V_{GS}=V_G-V_S \qquad V_{DS}=V_D-V_S $$

Modelo de pequeñas señales del NMOS en saturación:

$$ \Delta I_D=g_m\Delta V_{GS} \qquad g_m=g_{FS}=2k(V_{GS,Q}-V_{GS(th)}) $$

$$ A_V=\frac{\Delta v_o}{\Delta v_i} $$

$$ P=VI \qquad \eta=\frac{P_{\mathrm{carga}}}{P_{\mathrm{entrada}}} $$
<div style="page-break-before: always;"></div>

### Instrucciones para asignación de notas

Se aceptan desarrollos alternativos correctos. Los valores entre paréntesis con signo + corresponden a los puntajes parciales.

Por errores de cálculo se descuentan 0,05 pt; por errores conceptuales o de aplicación de fórmulas, 0,10 pt. Si corregir los errores permite obtener la respuesta correcta, se asigna el puntaje máximo menos los descuentos correspondientes. Para respuestas incompletas o con errores conceptuales, se suman los pasos correctos según los parciales de cada ejercicio.

No se descuenta dos veces el mismo error ni se asignan puntajes negativos. Se reconocen los pasos posteriores realizados correctamente, aunque utilicen un resultado previo equivocado.

### Nota al corrector: alternativa en la pregunta 2

Con el valor de $R_{DS(on)}$ declarado sin restringirlo a un valor de $v_i$, el modelo del formulario también admite, para $v_i=2\ V$, la solución en triodo $I_D=(5-2)/(150+4)=19.48\ mA$, con $V_{DS}=0.0779\ V\lt0.50\ V$. Tanto esta solución como la de saturación satisfacen las condiciones de sus respectivos modelos. Acepte cualquiera de las dos con su verificación y aplique los mismos parciales; no se exige encontrar ambas. Esta falta de unicidad proviene de combinar la aproximación de resistencia constante en triodo con una ley cuadrática de saturación independiente.
