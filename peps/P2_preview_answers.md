<!-- Impresión: papel Carta (Letter), escala 100 %, márgenes de 15 mm, sin encabezados/pies del navegador. -->
# <img src="https://julianodb.github.io/SISTEMAS_ELECTRONICOS_PARA_INGENIERIA_BIOMEDICA/img/logo_fing.png?raw=true" align="right" height="45"> Sistemas Electrónicos 2026/02
## Guía Prueba Escrita 2 — Respuestas

> **IMPORTANTE: Los ejercicios de esta guía son referenciales. La prueba puede incluir cualquier contenido cubierto en las clases 07 a 12.**

Puntaje referencial: 3 pt. Justifique sus respuestas e indique unidades.

1. Para el circuito siguiente, determine los voltajes de los nodos respecto de tierra y las corrientes por los diodos y las resistencias, señalando sus sentidos. Considere $V_{CC}=10\ V$, $R_6=3.3\ k\Omega$, $R_5=4.7\ k\Omega$, $R_7=2.2\ k\Omega$, $V_F=0.7\ V$ para ambos diodos y $V_Z=3.9\ V$. (1 pt)

    <img src="https://julianodb.github.io/electronic_circuits_diagrams/battery_diode_zener_3R_alt2.png" width="280">

    <table width="100%" height="407">
    <tr><td valign="top">Sean $V_x$ el nodo entre $R_6$ y $R_5$, y $V_y$ el nodo sobre el zener. Con $D_4$ en directa y el zener en ruptura, $V_y=V_Z=3.90\ V$ y $V_x=V_y+V_F=4.60\ V$. Los otros nodos son alimentación ($10\ V$) y tierra ($0\ V$). <b>(+0,25 pt)</b><br>$I_{R_6}=\frac{10-4.6}{3.3\ k\Omega}=1.636\ mA$, desde la alimentación hacia $V_x$; $I_{R_5}=\frac{4.6}{4.7\ k\Omega}=0.979\ mA$, desde $V_x$ hacia tierra; $I_{R_7}=\frac{10-3.9}{2.2\ k\Omega}=2.773\ mA$, desde la alimentación hacia $V_y$. <b>(+0,30 pt: 0,10 por cada corriente con su sentido)</b><br>Por LKC en $V_x$, $I_{D_4}=I_{R_6}-I_{R_5}=0.658\ mA$, desde $V_x$ hacia $V_y$ (ánodo a cátodo). <b>(+0,20 pt)</b><br>Por LKC en $V_y$, el zener conduce en inversa $I_Z=I_{R_7}+I_{D_4}=3.430\ mA$, desde $V_y$ hacia tierra (cátodo a ánodo). Las corrientes positivas en esos sentidos confirman los estados supuestos. <b>(+0,25 pt)</b></td></tr>
    </table>

    <div style="page-break-after: always;"></div>

2. En el circuito siguiente, el potenciómetro $R_{pot}=10\ k\Omega$ permite ajustar el voltaje $V_1$ en su cursor. Considere $V_2=5\ V$, $R_1=180\ \Omega$ y $R_2=1\ k\Omega$. El NMOS tiene $V_{GS(th)}=1.2\ V$, $k=0.012\ A/V^2$ y $R_{DS(on)}=33\ \Omega$. La corriente de compuerta es nula.

    Determine la corriente de drenador $I_D$ para cada caso independiente: $V_1=0.8\ V$, $V_1=1.5\ V$ y $V_1=4.5\ V$. Los valores de $V_1$ se miden respecto de tierra. Justifique la región de operación utilizada en cada caso. (2 pt)

    <img src="https://julianodb.github.io/electronic_circuits_diagrams/resistance_mosfet.png" width="280">

    <table width="100%" height="505">
    <tr><td valign="top">Como $I_G=0$, no hay caída de tensión en $R_2$: $V_G=V_1$. La fuente está a tierra, luego $V_{GS}=V_1$ y $V_{DS}=5-R_1I_D$. <b>(+0,20 pt)</b><br>Para $V_1=0.8\ V$, $V_{GS}=0.8\ V\lt V_{GS(th)}=1.2\ V$: el transistor está en corte. <b>(+0,40 pt)</b> Por tanto, $I_D=0$ y $V_{DS}=5\ V$. <b>(+0,20 pt)</b><br>Para $V_1=1.5\ V$, suponiendo saturación: $I_D=k(V_{GS}-V_{GS(th)})^2=0.012(1.5-1.2)^2=1.08\ mA$. <b>(+0,35 pt)</b><br>$V_{DS}=5-180(0.00108)=4.8056\ V\gt1.5-1.2=0.30\ V$. Se confirma saturación. <b>(+0,25 pt)</b><br>Para $V_1=4.5\ V$, suponiendo triodo, $5-R_1I_D=R_{DS(on)}I_D$; así, $I_D=\frac{5}{180+33}=23.47\ mA$. <b>(+0,35 pt)</b><br>$V_{DS}=33(0.023474)=0.7746\ V\lt4.5-1.2=3.30\ V$. Se confirma triodo. <b>(+0,25 pt)</b></td></tr>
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
