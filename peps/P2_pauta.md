<!-- Impresión: papel Carta (Letter), escala 100 %, márgenes de 15 mm, sin encabezados/pies del navegador. -->
# <img src="https://julianodb.github.io/SISTEMAS_ELECTRONICOS_PARA_INGENIERIA_BIOMEDICA/img/logo_fing.png?raw=true" align="right" height="45"> Sistemas Electrónicos 2026/02
## Prueba Escrita 2 — Pauta

Nombre: __________________________________________

Justifique sus respuestas e indique unidades.

1. Resuelva el circuito para **cada caso por separado**: indique los voltajes de los nodos respecto de tierra y las corrientes por los diodos y las resistencias, señalando sus sentidos. (2 pt)

    1. Considere $V_{CC}=12\ V$, $R_3=3.3\ k\Omega$, $R_4=4.7\ k\Omega$, $R_5=2.2\ k\Omega$, $V_F=0.7\ V$ para ambos diodos y $V_Z=3.3\ V$. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/battery_diode_zener_3R_alt3.png" width="280">

       <table width="100%" height="365">
       <tr><td valign="top">Sean $V_x$ el nodo entre $R_3$ y $R_4$, y $V_y$ el nodo sobre $D_2$. Con $D_2$ en directa y el zener en ruptura, $V_y=0.70\ V$ y $V_x=V_y+V_Z=4.00\ V$. Los otros nodos son tierra ($0\ V$) y alimentación ($12\ V$). <b>(+0,25 pt)</b><br>$I_{R_3}=\frac{12-4}{3.3\ k\Omega}=2.424\ mA$ desde la alimentación hacia $V_x$; $I_{R_4}=\frac{4}{4.7\ k\Omega}=0.851\ mA$ desde $V_x$ hacia tierra; $I_{R_5}=\frac{12-0.7}{2.2\ k\Omega}=5.136\ mA$ desde la alimentación hacia $V_y$. <b>(+0,30 pt: 0,10 por cada corriente con su sentido)</b><br>Por LKC, el zener conduce en inversa $I_Z=I_{R_3}-I_{R_4}=1.573\ mA$ desde $V_x$ hacia $V_y$ (cátodo a ánodo). <b>(+0,20 pt)</b><br>$I_{D_2}=I_{R_5}+I_Z=6.710\ mA$ desde $V_y$ hacia tierra. Ambas corrientes de diodo tienen el sentido supuesto. <b>(+0,25 pt)</b></td></tr>
       </table>

       <div style="page-break-after: always;"></div>

    2. Resuelva nuevamente el circuito, ahora con $V_{CC}=3\ V$. Este caso es independiente del anterior. Use $R_3=3.3\ k\Omega$, $R_4=4.7\ k\Omega$, $R_5=2.2\ k\Omega$, $V_F=0.7\ V$ para ambos diodos y $V_Z=3.3\ V$. Indique los voltajes de los nodos y las corrientes con sus sentidos. (1 pt)

       <img src="https://julianodb.github.io/electronic_circuits_diagrams/battery_diode_zener_3R_alt3.png" width="280">

       <table width="100%" height="590">
       <tr><td valign="top">El zener está bloqueado y $D_2$ conduce en directa. El nodo $V_x$ entre $R_3$ y $R_4$ vale $V_x=3\frac{4.7}{3.3+4.7}=1.7625\ V$; el nodo $V_y$ sobre $D_2$ vale $0.70\ V$. Tierra está a $0\ V$ y la alimentación a $3\ V$. <b>(+0,30 pt)</b><br>$I_{R_3}=I_{R_4}=\frac{3}{(3.3+4.7)\ k\Omega}=0.375\ mA$, desde la alimentación, por $V_x$, hacia tierra. $I_{R_5}=\frac{3-0.7}{2.2\ k\Omega}=1.045\ mA$, desde la alimentación hacia $V_y$. <b>(+0,30 pt: 0,10 por cada resistencia, con su sentido)</b><br>$I_Z=0$: el voltaje ánodo-cátodo del zener es $V_y-V_x=-1.0625\ V$, entre $-3.3\ V$ y $0.7\ V$. <b>(+0,20 pt)</b><br>$I_{D_2}=I_{R_5}=1.045\ mA$, desde $V_y$ hacia tierra. <b>(+0,20 pt)</b></td></tr>
       </table>

    <div style="page-break-after: always;"></div>

2. Un indicador luminoso se controla mediante el circuito siguiente, alimentado con $5\ V$. El LED tiene una caída constante $V_F=2.0\ V$ y $R_1=150\ \Omega$. El NMOS tiene $V_{GS(th)}=1.5\ V$, $k=0.020\ A/V^2$ y $R_{DS(on)}=4\ \Omega$. La fuente que impone $v_i$ es ideal y la corriente de compuerta es nula.

    Determine la corriente por el LED para cada caso independiente: $v_i=1\ V$, $v_i=2\ V$ y $v_i=5\ V$. Justifique la región de operación utilizada en cada caso. (2 pt)

    <img src="https://julianodb.github.io/electronic_circuits_diagrams/resistance_led_mosfet_2.png" width="175">

    <table width="100%" height="334">
    <tr><td valign="top">La fuente está a tierra y la corriente de compuerta es nula: $V_{GS}=v_i$ e $I_{LED}=I_D$.<br>Para $v_i=1\ V$, $V_{GS}\lt1.5\ V$: el NMOS está en corte y $I_{LED}=0$. <b>(+0,50 pt)</b><br>Para $v_i=2\ V$ (véase la nota al corrector), suponiendo saturación: $I_D=0.020(2-1.5)^2=5.00\ mA$. <b>(+0,40 pt)</b><br>$V_{DS}=5-2-150(0.005)=2.25\ V\gt V_{GS}-V_{GS(th)}=0.50\ V$. Se confirma saturación y $I_{LED}=5.00\ mA$. <b>(+0,35 pt)</b><br>Para $v_i=5\ V$, suponiendo triodo: $I_D=\frac{5-2}{150+4}=19.48\ mA$. <b>(+0,40 pt)</b><br>$V_{DS}=4(0.01948)=0.0779\ V\lt5-1.5=3.50\ V$. Se confirma triodo y $I_{LED}=19.48\ mA$. <b>(+0,35 pt)</b></td></tr>
    </table>

    <div style="page-break-after: always;"></div>

3. Para el circuito mostrado, determine el voltaje regulado $v_o$.  Considere $v_i=9\ V$, $R_z=1\ k\Omega$, $V_Z=2.5\ V$ y $R_1=R_2=12\ k\Omega$. El operacional es ideal, se alimenta entre 0 y $9\ V$ y la carga consume $50\ mA$. Suponga que el zener está en ruptura y que existe margen suficiente para regular. (1 pt)

    <img src="https://julianodb.github.io/electronic_circuits_diagrams/ldo_pmos.png" width="400">

    <table width="100%" height="466">
    <tr><td valign="top">La entrada no inversora mide el divisor de salida: $V_+=v_o\frac{R_2}{R_1+R_2}$; la inversora recibe la referencia $V_-=V_Z=2.5\ V$. <b>(+0,35 pt)</b><br>Como hay realimentación negativa y operación lineal, $V_+=V_-$. Por tanto, $v_o\frac{R_2}{R_1+R_2}=V_Z$. <b>(+0,35 pt)</b><br>$v_o=V_Z\frac{R_1+R_2}{R_2}=2.5\frac{12+12}{12}=5.00\ V$. <b>(+0,30 pt)</b></td></tr>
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

Operacional ideal con realimentación negativa y operación lineal: $V_+=V_-$, $i_+=i_-=0$.

$$ P=VI \qquad \eta=\frac{P_{\mathrm{carga}}}{P_{\mathrm{entrada}}} $$

<div style="page-break-before: always;"></div>

### Instrucciones para asignación de notas

Se aceptan desarrollos alternativos correctos. Los valores entre paréntesis con signo + corresponden a los puntajes parciales.

Por errores de cálculo se descuentan 0,05 pt; por errores conceptuales o de aplicación de fórmulas, 0,10 pt. Si corregir los errores permite obtener la respuesta correcta, se asigna el puntaje máximo menos los descuentos correspondientes. Para respuestas incompletas o con errores conceptuales, se suman los pasos correctos según los parciales de cada ejercicio.

No se descuenta dos veces el mismo error ni se asignan puntajes negativos. Se reconocen los pasos posteriores realizados correctamente, aunque utilicen un resultado previo equivocado.

### Nota al corrector: alternativa en la pregunta 2

Con el valor de $R_{DS(on)}$ declarado sin restringirlo a un valor de $v_i$, el modelo del formulario también admite, para $v_i=2\ V$, la solución en triodo $I_D=(5-2)/(150+4)=19.48\ mA$, con $V_{DS}=0.0779\ V\lt0.50\ V$. Tanto esta solución como la de saturación satisfacen las condiciones de sus respectivos modelos. Acepte cualquiera de las dos con su verificación y aplique los mismos parciales; no se exige encontrar ambas. Esta falta de unicidad proviene de combinar la aproximación de resistencia constante en triodo con una ley cuadrática de saturación independiente.
