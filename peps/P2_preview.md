<!-- Impresión: papel Carta (Letter), escala 100 %, márgenes de 15 mm, sin encabezados/pies del navegador. -->
# <img src="https://julianodb.github.io/SISTEMAS_ELECTRONICOS_PARA_INGENIERIA_BIOMEDICA/img/logo_fing.png?raw=true" align="right" height="45"> Sistemas Electrónicos 2026/02
## Guía Prueba Escrita 2


Preparación sobre diodos y transistores MOSFET. Dos ejercicios independientes. Puntaje referencial: 3 pt. Justifique sus respuestas e indique unidades.

1. Para el circuito siguiente, determine los voltajes de los nodos respecto de tierra y las corrientes por los diodos y las resistencias, señalando sus sentidos. Considere $V_{CC}=10\ V$, $R_6=3.3\ k\Omega$, $R_5=4.7\ k\Omega$, $R_7=2.2\ k\Omega$, $V_F=0.7\ V$ para ambos diodos y $V_Z=3.9\ V$. (1 pt)

    <img src="https://julianodb.github.io/electronic_circuits_diagrams/battery_diode_zener_3R_alt2.png" width="280">

    <table width="100%" height="465">
    <tr><td valign="top">&nbsp;</td></tr>
    </table>

    <div style="page-break-after: always;"></div>

2. El circuito siguiente controla un LED mediante un NMOS. La alimentación es de $5\ V$, el LED tiene $V_F=1.8\ V$ y las resistencias valen $R_{21}=1\ k\Omega$ y $R_{22}=180\ \Omega$. El transistor tiene $V_{GS(th)}=1.2\ V$, $k=0.012\ A/V^2$ y $R_{DS(on)}=33\ \Omega$. La fuente que impone $v_i$ es ideal y la corriente de compuerta es nula.

    Determine la corriente por el LED para cada caso independiente: $v_i=0.8\ V$, $v_i=1.5\ V$ y $v_i=4.5\ V$. Justifique la región de operación utilizada en cada caso. (2 pt)

    <img src="https://julianodb.github.io/electronic_circuits_diagrams/resistance_led_mosfet.png" width="210">

    <table width="100%" height="379">
    <tr><td valign="top">&nbsp;</td></tr>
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
