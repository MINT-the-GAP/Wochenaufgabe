<!--
author: Martin Lommatzsch
version: 1.1.0
language: de
narrator: Deutsch Female
mode: Presentation
comment: Probeklausur für Mathematik in Klasse 11 zur Analysis mit Differentialrechnung, Kurvenrekonstruktion und exponentiellen Modellen.
tags: Mathematik, Klasse 11, Probeklausur, Analysis, Differentialrechnung, Kurvenrekonstruktion, Kurvendiskussion, Exponentialfunktion, Logarithmus


import: https://raw.githubusercontent.com/MINT-the-GAP/lia-DynFlex/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-timer/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-board-mode/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-marker/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-annotation/refs/heads/main/README.md
import: https://raw.githubusercontent.com/liaTemplates/algebrite/master/README.md
import: https://raw.githubusercontent.com/liaTemplates/JSXGraph/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-canvas-ocr/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-orthography/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-Mathe/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-navigation/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-kachel/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-resetter/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-coordinate/refs/heads/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-freeze-v2/main/README.md
import: https://raw.githubusercontent.com/MINT-the-GAP/lia-mathpath/refs/heads/master/README.md

@Tutorial: <lia-mathpath-explain data-lia-explain-topic="Tutorial"></lia-mathpath-explain>
-->

# Probeklausur Klasse 11 – Analysis

> Letztes Update am 01.12.2026

Diese Probearbeit enthält mehr Aufgaben als eine reguläre Klausur. Nutze sie, um unterschiedliche Aufgabenarten zu wiederholen und deine Lösungswege selbstständig zu kontrollieren.

> [!CAUTION]
> <h2> @Tutorial </h2>

Im Tutorial lernst du die Bedienung der Eingabefelder, Erklärhilfen, Lösungen und Schreibflächen kennen. Kehre danach zu dieser Probeklausur zurück.

> [!IMPORTANT]
> Notiere deine Rechenwege und Begründungen auf dem Rechenblatt. Gib Ergebnisse exakt an, sofern keine Rundung gefordert ist. Runde erst das Endergebnis.

Wische weiter oder nutze unten links den Pfeil neben der Seitenzahl.

**Aufgaben 1–5:** ohne Taschenrechner.

**Aufgaben 6–10:** mit Taschenrechner und zugelassener Formelsammlung.

## Aufgabe 1: Grundlegende und höhere Ableitungen

<section class="dynFlex" data-basis="48%" data-min="30%">

<div class="flex-child">

__$a)\;\;$__ **Bestimme** die erste Ableitung von $f(x)=4x^5-3x^4+6x^2-2x+7$.

<!-- data-hint-button="1" data-solution-button="3" -->
$f'(x)=$ [[ 20*x^4-12*x^3+12*x-2 ]] @canvas
@Algebrite.check(`20*x^4-12*x^3+12*x-2`)
[[?]] @Explain
*****************
Mit der Faktor-, Summen- und Potenzregel ergibt sich

$$
\begin{aligned}
f'(x)
&=4\cdot5x^{4}-3\cdot4x^{3}\\
&\quad+6\cdot2x-2\cdot1+0\\
&=20x^4-12x^3+12x-2.
\end{aligned}
$$

Der konstante Summand $7$ liefert die Ableitung $0$.
*****************

@resetter

@ADetails(`2=BE;Potenzen, Ableitungen, Potenzregel`)

</div>

<div class="flex-child">

__$b)\;\;$__ **Bestimme** die zweite und die dritte Ableitung von

$$
g(x)=\frac56x^6-\frac34x^4+\frac23x^3-5.
$$

<!-- data-hint-button="1" data-solution-button="3" -->
$g''(x)=$ [[ 25*x^4-9*x^2+4*x ]] @canvas, $g'''(x)=$ [[ 100*x^3-18*x+4 ]] @canvas
@Algebrite.check(`[25*x^4-9*x^2+4*x;100*x^3-18*x+4]`)
[[?]] @Explain
*****************
Leite den Term dreimal nacheinander ab. Die Bruchkoeffizienten werden in jedem Schritt mit dem jeweiligen Exponenten multipliziert.

$$
\begin{aligned}
g'(x)&=\frac56\cdot6x^5-\frac34\cdot4x^3
        +\frac23\cdot3x^2+0\\
     &=5x^5-3x^3+2x^2,\\[4pt]
g''(x)&=5\cdot5x^4-3\cdot3x^2+2\cdot2x\\
      &=25x^4-9x^2+4x,\\[4pt]
g'''(x)&=25\cdot4x^3-9\cdot2x+4\\
       &=100x^3-18x+4.
\end{aligned}
$$
*****************

@resetter

@ADetails(`3=BE;Potenzen, Ableitungen, Höhere Ableitungen`)

</div>

</section>

__$c)\;\;$__ **Berechne** die lokale Änderungsrate von $p(x)=\frac13x^3-x^2+4$ an der Stelle $x=3$.

<!-- data-hint-button="1" data-solution-button="3" -->
$p'(3)=$ [[ 3 ]] @canvas
@Algebrite.check(`3`)
[[?]] @Explain
*****************
Die lokale Änderungsrate an der Stelle $x=3$ ist der Ableitungswert $p'(3)$.

$$
\begin{aligned}
p'(x)&=\frac13\cdot3x^2-2x+0=x^2-2x,\\
p'(3)&=3^2-2\cdot3=9-6=3.
\end{aligned}
$$

Die lokale Änderungsrate beträgt $3$.
*****************

@resetter

@ADetails(`2=BE;Potenzen, Ableitungen, Änderungsrate`)

## Aufgabe 2: Ableitungsregeln

**Bestimme** jeweils die erste Ableitung.

<section class="dynFlex" data-basis="48%" data-min="30%">

<div class="flex-child">

__$a)\;\;$__ $f(x)=(x^2-3x)e^x$

<!-- data-hint-button="1" data-solution-button="3" -->
$f'(x)=$ [[ (x^2-x-3)*e^x ]] @canvas
@Algebrite.check(`(x^2-x-3)*e^x`)
[[?]] @Explain
*****************
Setze $u(x)=x^2-3x$ und $v(x)=e^x$. Dann gilt $u'(x)=2x-3$ und $v'(x)=e^x$.

$$
\begin{aligned}
f'(x)&=u'(x)v(x)+u(x)v'(x)\\
     &=(2x-3)e^x+(x^2-3x)e^x\\
     &=\bigl(2x-3+x^2-3x\bigr)e^x\\
     &=(x^2-x-3)e^x.
\end{aligned}
$$
*****************

@resetter

@ADetails(`3=BE;Terme, Ableitungen, Produktregel`)

</div>

<div class="flex-child">

__$b)\;\;$__ $g(x)=\dfrac{2x-3}{x^2+2}$

<!-- data-hint-button="1" data-solution-button="3" -->
$g'(x)=$ [[ (-2*x^2+6*x+4)/(x^2+2)^2 ]] @canvas
@Algebrite.check(`(-2*x^2+6*x+4)/(x^2+2)^2`)
[[?]] @Explain
*****************
Der Zähler $u(x)=2x-3$ hat die Ableitung $u'(x)=2$. Für den Nenner $v(x)=x^2+2$ gilt $v'(x)=2x$ und $v(x)\geq2$. Damit ist die Quotientenregel für alle reellen $x$ anwendbar.

$$
\begin{aligned}
g'(x)&=\frac{u'(x)v(x)-u(x)v'(x)}{v(x)^2}\\
     &=\frac{2(x^2+2)-(2x-3)\cdot2x}{(x^2+2)^2}\\
     &=\frac{2x^2+4-4x^2+6x}{(x^2+2)^2}\\
     &=\frac{-2x^2+6x+4}{(x^2+2)^2}.
\end{aligned}
$$
*****************

@resetter

@ADetails(`3=BE;Terme, Ableitungen, Quotientenregel`)

</div>

<div class="flex-child">

__$c)\;\;$__ $h(x)=e^{2x^2+3x-1}$

<!-- data-hint-button="1" data-solution-button="3" -->
$h'(x)=$ [[ (4*x+3)*e^(2*x^2+3*x-1) ]] @canvas
@Algebrite.check(`(4*x+3)*e^(2*x^2+3*x-1)`)
[[?]] @Explain
*****************
Die innere Funktion ist $u(x)=2x^2+3x-1$, die äußere Funktion $v(z)=e^z$.

$$
\begin{aligned}
u'(x)&=2\cdot2x+3=4x+3,\\
v'(z)&=e^z,\\
h'(x)&=v'(u(x))\cdot u'(x)\\
     &=e^{2x^2+3x-1}(4x+3)\\
     &=(4x+3)e^{2x^2+3x-1}.
\end{aligned}
$$
*****************

@resetter

@ADetails(`3=BE;Terme, Ableitungen, Kettenregel`)

</div>

<div class="flex-child">

__$d)\;\;$__ $k(x)=(1-3x)^4$

<!-- data-hint-button="1" data-solution-button="3" -->
$k'(x)=$ [[ -12*(1-3*x)^3 ]] @canvas
@Algebrite.check(`-12*(1-3*x)^3`)
[[?]] @Explain
*****************
Setze $u(x)=1-3x$ und $v(z)=z^4$. Die Ableitungen lauten $u'(x)=-3$ und $v'(z)=4z^3$.

$$
\begin{aligned}
k'(x)&=v'(u(x))\cdot u'(x)\\
     &=4(1-3x)^3\cdot(-3)\\
     &=-12(1-3x)^3.
\end{aligned}
$$
*****************

@resetter

@ADetails(`2=BE;Potenzen, Ableitungen, Kettenregel`)

</div>

</section>

## Aufgabe 3: Exponentialgleichungen

<section class="dynFlex" data-basis="48%" data-min="30%">

<div class="flex-child">

__$a)\;\;$__ **Löse** die Gleichung $8^{x+1}=4^{2x-1}$.

<!-- data-hint-button="1" data-solution-button="3" -->
$x=$ [[ 5 ]] @canvas
@Algebrite.check(`5`)
[[?]] @Explain
*****************
Schreibe $8=2^3$ und $4=2^2$.

$$
\begin{aligned}
8^{x+1}&=4^{2x-1}\\
(2^3)^{x+1}&=(2^2)^{2x-1}\\
2^{3x+3}&=2^{4x-2}.
\end{aligned}
$$

Da $u\mapsto2^u$ streng monoton steigt, sind die Potenzen genau dann gleich, wenn ihre Exponenten gleich sind.

$$
\begin{aligned}
3x+3&=4x-2 &&\mid -3x+2\\
5&=x.
\end{aligned}
$$

Setze $x=5$ zur Probe in beide Seiten ein.

$$
8^{5+1}=(2^3)^6=2^{18}=(2^2)^9=4^{2\cdot5-1}.
$$

Damit ist $L=\{5\}$.
*****************

@resetter

@ADetails(`3=BE;Potenzen, Gleichung, Exponentialgleichung`)

</div>

<div class="flex-child">

__$b)\;\;$__ **Löse** die Gleichung $4e^{3x-2}+5=33$. **Gib** das Ergebnis als exakten Logarithmusterm **an**.

<!-- data-hint-button="1" data-solution-button="3" -->
$x=$ [[ (ln(7)+2)/3 ]] @canvas
@Algebrite.check(`(ln(7)+2)/3`)
[[?]] @Explain
*****************
Isoliere zuerst den Exponentialterm. Nach dem Teilen durch $4$ sind beide Seiten positiv, sodass der natürliche Logarithmus angewendet werden kann.

$$
\begin{aligned}
4e^{3x-2}+5&=33 &&\mid -5\\
4e^{3x-2}&=28 &&\mid :4\\
e^{3x-2}&=7 &&\mid \ln\\
3x-2&=\ln(7) &&\mid +2\\
3x&=\ln(7)+2 &&\mid :3\\
x&=\frac{\ln(7)+2}{3}.
\end{aligned}
$$

Mit dem gefundenen $x$ gilt $3x-2=\ln(7)$. Die linke Seite der Ausgangsgleichung ergibt in der Probe

$$
4e^{\ln(7)}+5=4\cdot7+5=33.
$$
*****************

@resetter

@ADetails(`3=BE;Logarithmus, Gleichung, Exponentialgleichung`)

</div>

</section>

## Aufgabe 4: Vom Ableitungsgraphen zur Tangente

Abgebildet ist der Graph der Ableitungsfunktion $f'$ einer auf $\mathbb{R}$ definierten Funktion $f$. Die Ableitungsfunktion ist eine Polynomfunktion dritten Grades. Es gilt $f(0)=3$.

@CoordinateSystem(`xmin=-4.5;xmax=5;ymin=-5;ymax=5;width=600;id=PK112A4Ableitung;1;1;0`)
@AxisLabel(`id=PK112A4Ableitung;xlabel=x;ylabel=f'(x)`)
@PlotFunction(`PK112A4Ableitung;Ableitung=0;(x+2)^2*(x-4)/8;#2071b5`)

__$a)\;\;$__ **Bestimme** aus dem Graphen die Funktionsgleichung von $f'$. **Begründe** deinen Ansatz mit den Achsenschnittpunkten und dem Verlauf an den Nullstellen.

<!-- data-hint-button="1" data-solution-button="3" -->
$f'(x)=$ [[ (x+2)^2*(x-4)/8 ]] @canvas
@Algebrite.check(`(x+2)^2*(x-4)/8`)
[[?]] @Explain
*****************
Der Graph von $f'$ berührt die Abszissenachse bei $x=-2$ und schneidet sie bei $x=4$. Die Vielfachheit bei $-2$ ist damit gerade und mindestens zwei, die bei $4$ ist ungerade und mindestens eins. Der Grad drei erzwingt die Vielfachheiten zwei und eins. Der Ansatz lautet daher

$$
f'(x)=a(x+2)^2(x-4),\qquad a\ne0.
$$

Der Ordinatenachsenabschnitt des Ableitungsgraphen ist $-2$.

$$
\begin{aligned}
-2=f'(0)&=a(0+2)^2(0-4)\\
        &=-16a &&\mid :(-16)\\
a&=\frac18.
\end{aligned}
$$

Damit gilt

$$
f'(x)=\frac18(x+2)^2(x-4)=\frac18(x^3-12x-16).
$$

Die Probe ergibt $f'(-2)=f'(4)=0$ und $f'(0)=\frac18\cdot4\cdot(-4)=-2$.
*****************

@resetter

@ADetails(`5=BE;Potenzen, Kurvenrekonstruktion, Ableitungen, Nullstellen`)

__$b)\;\;$__ **Bestimme** die Extremstelle und die beiden Wendestellen von $f$. **Zeige**, welche Wendestelle zu einem Sattelpunkt gehört. Gib die Wendestellen in aufsteigender Reihenfolge an.

<!-- data-hint-button="1" data-solution-button="3" -->
$x_\mathrm{E}=$ [[ 4 ]] @canvas, $x_{\mathrm{W},1}=$ [[ -2 ]] @canvas, $x_{\mathrm{W},2}=$ [[ 2 ]] @canvas, $x_\mathrm{S}=$ [[ -2 ]] @canvas
@Algebrite.check(`[4;-2;2;-2]`)
[[?]] @Explain
*****************
Berechne zuerst die stationären Stellen.

$$
\begin{aligned}
f'(x)=0
&\iff \frac18(x+2)^2(x-4)=0\\
&\iff x=-2\quad\text{oder}\quad x=4.
\end{aligned}
$$

Der Faktor $(x+2)^2$ ist außerhalb von $x=-2$ positiv. Das Vorzeichen von $f'$ ergibt sich daher aus $x-4$.

$$
\begin{array}{c|ccc}
x & x<-2 & -2<x<4 & x>4\\
\hline
f'(x)& - & - & +
\end{array}
$$

Bei $x=4$ wechselt $f'$ von negativ zu positiv. Dort liegt ein Tiefpunkt. Bei $x=-2$ bleibt das Vorzeichen negativ.

Für die Wendestellen differenziert man den ausmultiplizierten Term.

$$
\begin{aligned}
f''(x)&=\frac18(3x^2-12)=\frac38(x^2-4),\\
f''(x)=0&\iff x^2=4\iff x=-2\quad\text{oder}\quad x=2,\\
f'''(x)&=\frac34x,\qquad
f'''(-2)=-\frac32,\quad f'''(2)=\frac32.
\end{aligned}
$$

Beide Werte der dritten Ableitung sind ungleich null, also sind $-2$ und $2$ Wendestellen. Wegen $f'(-2)=0$ ist die Tangente bei $x=-2$ waagerecht. Diese Wendestelle gehört zu einem Sattelpunkt. Bei $x=2$ hat die Wendetangente die Steigung $f'(2)=\frac18\cdot16\cdot(-2)=-4$.
*****************

@resetter

@ADetails(`6=BE;Negative Zahlen, Wendestellen, Extremstellen, Sattelpunkt`)

__$c)\;\;$__ **Berechne** die Gleichung der Tangente an den Graphen von $f$ an der Stelle $x_0=0$. **Bestimme** die beiden weiteren Stellen, an denen die Tangenten dieselbe Steigung haben. Gib diese Stellen exakt und in aufsteigender Reihenfolge an.

<!-- data-hint-button="1" data-solution-button="3" -->
$t(x)=$ [[ -2*x+3 ]] @canvas, $x_1=$ [[ -2*sqrt(3) ]] @canvas, $x_2=$ [[ 2*sqrt(3) ]] @canvas
@Algebrite.check(`[-2*x+3;-2*sqrt(3);2*sqrt(3)]`)
[[?]] @Explain
*****************
Die Tangente an der Stelle $x_0=0$ hat die Steigung $f'(0)=-2$. Der Berührpunkt ist $(0\mid3)$.

$$
\begin{aligned}
t(x)&=f'(0)(x-0)+f(0)\\
    &=(-2)(x-0)+3=-2x+3.
\end{aligned}
$$

Weitere Berührstellen mit derselben Steigung erfüllen $f'(x)=-2$.

$$
\begin{aligned}
\frac18(x^3-12x-16)&=-2 &&\mid \cdot 8\\
x^3-12x-16&=-16 &&\mid +16\\
x^3-12x&=0\\
x(x^2-12)&=0.
\end{aligned}
$$

Der Faktor $x$ liefert die bereits verwendete Stelle $0$. Der zweite Faktor liefert $x^2=12$, also $x_1=-2\sqrt{3}$ und $x_2=2\sqrt{3}$.

Für beide neuen Stellen gilt $x^3-12x=x(x^2-12)=0$. Damit ist in beiden Fällen $f'(x)=\frac18(-16)=-2$.
*****************

@resetter

@ADetails(`5=BE;Gleichung, Tangente, Parallelität`)

__$d)\;\;$__ Der zweite Graph zeigt $f$ selbst. **Zeichne** die Tangente an den Graphen von $f$ an der Stelle $x_0=0$. Wähle anschließend im Werkzeugmenü „Zeichnung erkennen“ und klicke auf deinen Strich. Verwende den Typ „Lineare Funktion“.

@CoordinateSystem(`xmin=-4.5;xmax=4.5;ymin=-4;ymax=7;width=550;id=PK112A4Tangente;1;1;1`)
@AxisLabel(`id=PK112A4Tangente;xlabel=x;ylabel=y`)
@PlotFunction(`PK112A4Tangente;f;x^4/32-3*x^2/4-2*x+3;#2071b5`)
@DGS(`PK112A4Tangente;tools=[910;920;930];restrictions=[100]`)

@ReconstructionWithOptions(`PK112A4Tangente;-2*x+3;0.2`,`<!-- data-hint-button="1" data-solution-button="3" -->`)
[[?]] @Explain
*****************
Berechne zur Konstruktion der Geraden die Ordinaten zweier Punkte und des Berührpunkts.

$$
\begin{aligned}
t(-1)&=-2\cdot(-1)+3=5,\\
t(0)&=-2\cdot0+3=3,\\
t(2)&=-2\cdot2+3=-1.
\end{aligned}
$$

Die Gerade durch $(-1\mid5)$ und $(2\mid-1)$ hat die Steigung

$$
m=\frac{-1-5}{2-(-1)}=\frac{-6}{3}=-2.
$$

Sie geht durch den Berührpunkt $(0\mid3)$, denn $t(0)=f(0)=3$. Außerdem gilt $t'(0)=-2=f'(0)$.
*****************

@resetter

@ADetails(`3=BE;Gleichung, Tangente, Zeichnen`)

## Aufgabe 5: Eigenschaften einer Logarithmusfunktion

Gegeben ist die Funktion $f$ mit $f(x)=\ln(x-1)-x+2$.

__$a)\;\;$__ **Bestimme** den größtmöglichen reellen Definitionsbereich $\mathbb{D}_f$ und **berechne** $f(2)$. **Wähle** die passende Kombination aus.

<!-- data-hint-button="1" data-solution-button="3" -->
[( )] $\mathbb{D}_f=\left[1;+\infty\right[$ und $f(2)=0$
[( )] $\mathbb{D}_f=\left]1;+\infty\right[$ und $f(2)=1$
[(X)] $\mathbb{D}_f=\left]1;+\infty\right[$ und $f(2)=0$
[( )] $\mathbb{D}_f=\left]0;+\infty\right[$ und $f(2)=-1$
[[?]] @Explain
*****************
Das Argument des natürlichen Logarithmus muss positiv sein.

$$
\begin{aligned}
x-1&>0 &&\mid +1\\
x&>1.
\end{aligned}
$$

Damit ist $\mathbb{D}_f=\{x\in\mathbb{R}\mid x>1\}=\left]1;+\infty\right[$. Da $2\in\mathbb{D}_f$ gilt, kann man einsetzen.

$$
f(2)=\ln(2-1)-2+2=\ln(1)+0=0.
$$
*****************

@resetter

@ADetails(`2=BE;Logarithmus, Mengen, Definitionsbereich, Funktionswert`)

__$b)\;\;$__ **Zeige**, dass der Graph von $f$ genau einen Extrempunkt besitzt. **Bestimme** seine Koordinaten und **begründe**, ob der Graph die Abszissenachse in diesem Punkt schneidet oder berührt.

<!-- data-hint-button="1" data-solution-button="3" -->
$E($ [[ 2 ]] @canvas $\,\mid\,$ [[ 0 ]] @canvas $)$
@Algebrite.check(`[2;0]`)
[[?]] @Explain
*****************
Für $x\in\mathbb{D}_f$ ergibt sich mit der Kettenregel

$$
\begin{aligned}
f'(x)&=\frac{1}{x-1}\cdot1-1\\
     &=\frac{1-(x-1)}{x-1}=\frac{2-x}{x-1}.
\end{aligned}
$$

Da der Nenner $x-1$ im Definitionsbereich positiv ist, gilt

$$
f'(x)=0\iff 2-x=0\iff x=2.
$$

Für $1<x<2$ ist $f'(x)>0$, für $x>2$ ist $f'(x)<0$. Der Vorzeichenwechsel von positiv zu negativ liefert einen Hochpunkt. Mit $f(2)=\ln(1)-2+2=0$ folgt $H(2\mid0)$.

Die Tangente an dieser Stelle ergibt sich aus

$$
t(x)=f'(2)(x-2)+f(2)=0\cdot(x-2)+0=0.
$$

Links von $2$ steigt $f$ streng monoton bis zum Wert $0$, rechts davon fällt $f$ streng monoton. Somit liegt der Graph auf beiden Seiten von $H$ unterhalb der Abszissenachse und berührt sie in $H$.
*****************

@resetter

@ADetails(`5=BE;Logarithmus, Gleichung, Ableitungen, Extrempunkt, Nullstellen`)

## Aufgabe 6: Kurvenrekonstruktion

__$a)\;\;$__ Der Graph der gesuchten quadratischen Funktion besitzt den Tiefpunkt $T(-2\mid-6)$ und schneidet die Abszissenachse bei $x=1$. **Bestimme** die Funktionsgleichung.

<!-- data-hint-button="1" data-solution-button="3" -->
$f(x)=$ [[ 2/3*(x+2)^2-6 ]] @canvas
@Algebrite.check(`2/3*(x+2)^2-6`)
[[?]] @Explain
*****************
Der Tiefpunkt $T(-2\mid-6)$ liefert die Scheitelpunktform $f(x)=a(x+2)^2-6$. Weil $x=1$ eine Nullstelle ist, gilt

$$
\begin{aligned}
0=f(1)&=a(1+2)^2-6\\
      &=9a-6 &&\mid +6\\
6&=9a &&\mid :9\\
a&=\frac23.
\end{aligned}
$$

Damit lautet die Funktionsgleichung in Scheitelpunkt- und in Normalform

$$
\begin{aligned}
f(x)&=\frac23(x+2)^2-6\\
    &=\frac23(x^2+4x+4)-6\\
    &=\frac23x^2+\frac83x-\frac{10}{3}.
\end{aligned}
$$

Mit $f'(x)=\frac43(x+2)$ und $f''(x)=\frac43$ ergibt die Probe

$$
\begin{aligned}
f(-2)&=-6,\quad f'(-2)=0,\quad f''(-2)=\frac43>0,\\
f(1)&=\frac23\cdot9-6=0,\quad f'(1)=4.
\end{aligned}
$$

Somit ist $T(-2\mid-6)$ ein Tiefpunkt, und der Graph schneidet die Abszissenachse bei $x=1$.
*****************

@resetter

@ADetails(`4=BE;Gleichung, Kurvenrekonstruktion, Scheitelpunktform`)

__$b)\;\;$__ Der Graph einer gesuchten Funktion dritten Grades besitzt den Wendepunkt $W(2\mid4)$ und berührt die Abszissenachse im Koordinatenursprung. **Stelle** ein Gleichungssystem für die Koeffizienten **auf** und **bestimme** die Funktionsgleichung. Notiere das Gleichungssystem auf deinem Rechenblatt.

<!-- data-hint-button="1" data-solution-button="3" -->
$f(x)=$ [[ -1/4*x^3+3/2*x^2 ]] @canvas
@Algebrite.check(`-1/4*x^3+3/2*x^2`)
[[?]] @Explain
*****************
Die gesuchte Funktion hat den Ansatz

$$
\begin{aligned}
f(x)&=ax^3+bx^2+cx+d,\qquad a\ne0,\\
f'(x)&=3ax^2+2bx+c,\\
f''(x)&=6ax+2b.
\end{aligned}
$$

Die Berührung im Ursprung liefert einen Funktionswert und eine waagerechte Tangente. Der Wendepunkt liefert einen Funktionswert und eine Nullstelle der zweiten Ableitung.

$$
\begin{aligned}
\text{(I)}\quad &f(0)=0   &&\iff d=0,\\
\text{(II)}\quad &f'(0)=0 &&\iff c=0,\\
\text{(III)}\quad &f(2)=4 &&\iff 8a+4b+2c+d=4,\\
\text{(IV)}\quad &f''(2)=0 &&\iff 12a+2b=0.
\end{aligned}
$$

Aus (IV) folgt $2b=-12a$, also $b=-6a$. Setze $b=-6a$, $c=0$ und $d=0$ in (III) ein.

$$
\begin{aligned}
8a+4(-6a)&=4\\
-16a&=4 &&\mid :(-16)\\
a&=-\frac14,\qquad b=-6\left(-\frac14\right)=\frac32.
\end{aligned}
$$

Die Funktionsgleichung lautet $f(x)=-\frac14x^3+\frac32x^2$.

$$
\begin{aligned}
f'(x)&=-\frac34x^2+3x,\quad f''(x)=-\frac32x+3,\quad f'''(x)=-\frac32,\\
f(0)&=0,\quad f'(0)=0,\quad f''(0)=3>0,\\
f(2)&=-\frac14\cdot8+\frac32\cdot4=4,\\
f''(2)&=-\frac32\cdot2+3=0,\quad f'''(2)=-\frac32\ne0.
\end{aligned}
$$

Der Tiefpunkt $T(0\mid0)$ bestätigt die Berührung der Abszissenachse. Die letzten beiden Zeilen bestätigen den Wendepunkt $W(2\mid4)$.
*****************

@resetter

@ADetails(`6=BE;Gleichungssysteme, Kurvenrekonstruktion, Wendepunkt`)

__$c)\;\;$__ Der Graph einer gesuchten Funktion vierten Grades ist achsensymmetrisch zur Ordinatenachse. Er besitzt den Wendepunkt $W(1\mid7)$ und schneidet die Ordinatenachse bei $y=2$. **Bestimme** die Funktionsgleichung.

<!-- data-hint-button="1" data-solution-button="3" -->
$g(x)=$ [[ -x^4+6*x^2+2 ]] @canvas
@Algebrite.check(`-x^4+6*x^2+2`)
[[?]] @Explain
*****************
Die Achsensymmetrie zur Ordinatenachse bedeutet $g(-x)=g(x)$ für alle $x$. Die Koeffizienten der ungeraden Potenzen sind deshalb null. Der Ansatz und die benötigten Ableitungen lauten

$$
\begin{aligned}
g(x)&=ax^4+bx^2+c,\qquad a\ne0,\\
g'(x)&=4ax^3+2bx,\qquad g''(x)=12ax^2+2b.
\end{aligned}
$$

$$
\begin{aligned}
\text{(I)}\quad &g(0)=2 &&\iff c=2,\\
\text{(II)}\quad &g(1)=7 &&\iff a+b+c=7,\\
\text{(III)}\quad &g''(1)=0 &&\iff 12a+2b=0.
\end{aligned}
$$

Mit (I) wird aus (II) die Gleichung $a+b=5$. Aus (III) folgt $b=-6a$. Setze ein und berechne die Koeffizienten.

$$
\begin{aligned}
a-6a&=5\\
-5a&=5 &&\mid :(-5)\\
a&=-1,\qquad b=-6(-1)=6,\qquad c=2.
\end{aligned}
$$

Damit gilt $g(x)=-x^4+6x^2+2$. Der Term enthält nur gerade Potenzen und einen konstanten Summanden. Die übrigen Bedingungen prüft man durch Einsetzen.

$$
\begin{aligned}
g(0)&=2,\qquad g(1)=-1+6+2=7,\\
g''(1)&=-12\cdot1^2+12=0,\qquad g'''(1)=-24\cdot1\ne0.
\end{aligned}
$$

Der Graph schneidet die Ordinatenachse bei $y=2$ und besitzt den Wendepunkt $W(1\mid7)$.
*****************

@resetter

@ADetails(`6=BE;Gleichungssysteme, Kurvenrekonstruktion, Symmetrie, Wendepunkt`)

## Aufgabe 7: Geführte Kurvendiskussion eines Polynoms

Gegeben ist die Funktion

$$
f(x)=\frac12x^4-4x^2+6.
$$

<section class="dynFlex" data-basis="48%" data-min="30%">

<div class="flex-child">

__$a)\;\;$__ **Gib** den Definitionsbereich $\mathbb{D}_f$ und den Wertebereich $\mathbb{W}_f$ **an**.

<!-- data-hint-button="1" data-solution-button="3" -->
$\mathbb{D}_f=$ [[($\mathbb{R}$)|$\left[0;+\infty\right[$|$[-2;2]$]], $\mathbb{W}_f=$ [[$\mathbb{R}$|$\left]-\infty;6\right]$|($\left[-2;+\infty\right[$)]]
[[?]] @Explain
*****************
Als Polynomfunktion ist $f$ für alle reellen $x$ definiert. Für den Wertebereich ergänzt man quadratisch in $x^2$.

$$
\begin{aligned}
f(x)&=\frac12(x^4-8x^2)+6\\
    &=\frac12(x^4-8x^2+16)-8+6\\
    &=\frac12(x^2-4)^2-2.
\end{aligned}
$$

Das Quadrat ist stets nichtnegativ. Es wird genau dann null, wenn $x^2=4$, also $x=\pm2$. Damit ist $f(\pm2)=-2$ der kleinste Funktionswert. Da $f$ stetig ist und für $x\to+\infty$ unbegrenzt wächst, wird jeder größere Wert erreicht.

$$
\mathbb{D}_f=\mathbb{R},\qquad \mathbb{W}_f=\left[-2;+\infty\right[.
$$
*****************

@resetter

@ADetails(`3=BE;Mengen, Kurvendiskussion, Definitionsbereich, Wertebereich`)

</div>

<div class="flex-child">

__$b)\;\;$__ **Untersuche** die Symmetrie zur Ordinatenachse und zum Ursprung und **bestimme** die Grenzwerte für $x\to-\infty$ und $x\to+\infty$.

<!-- data-hint-button="1" data-solution-button="3" -->
[( )] Der Graph ist zum Ursprung punktsymmetrisch. Beide Grenzwerte sind $+\infty$.
[( )] Der Graph ist achsensymmetrisch zur Ordinatenachse. Beide Grenzwerte sind $-\infty$.
[(X)] Der Graph ist achsensymmetrisch zur Ordinatenachse. Beide Grenzwerte sind $+\infty$.
[( )] Der Graph besitzt keine der beiden Symmetrien. Der linke Grenzwert ist $-\infty$, der rechte $+\infty$.
[[?]] @Explain
*****************
Setze $-x$ in den Funktionsterm ein.

$$
\begin{aligned}
f(-x)&=\frac12(-x)^4-4(-x)^2+6\\
     &=\frac12x^4-4x^2+6=f(x).
\end{aligned}
$$

Der Graph ist achsensymmetrisch zur Ordinatenachse. Eine Punktsymmetrie zum Ursprung würde $f(0)=-f(0)$ und damit $f(0)=0$ voraussetzen. Hier gilt $f(0)=6$.

Für $x\ne0$ liefert das Ausklammern der höchsten Potenz

$$
f(x)=x^4\left(\frac12-\frac4{x^2}+\frac6{x^4}\right).
$$

Für $x\to\pm\infty$ strebt die Klammer gegen $\frac12>0$, während $x^4\to+\infty$. Daher gilt

$$
\lim_{x\to-\infty}f(x)=+\infty,\qquad
\lim_{x\to+\infty}f(x)=+\infty.
$$
*****************

@resetter

@ADetails(`3=BE;Potenzen, Kurvendiskussion, Symmetrie, Grenzwerte`)

</div>

<div class="flex-child">

__$c)\;\;$__ **Berechne** die Schnittpunkte mit beiden Koordinatenachsen. Gib die Nullstellen in aufsteigender Reihenfolge an.

<!-- data-hint-button="1" data-solution-button="3" -->
$S_y(0\mid$ [[ 6 ]] @canvas $)$, $x_1=$ [[ -sqrt(6) ]] @canvas, $x_2=$ [[ -sqrt(2) ]] @canvas, $x_3=$ [[ sqrt(2) ]] @canvas, $x_4=$ [[ sqrt(6) ]] @canvas
@Algebrite.check(`[6;-sqrt(6);-sqrt(2);sqrt(2);sqrt(6)]`)
[[?]] @Explain
*****************
Der Schnittpunkt mit der Ordinatenachse ergibt sich aus $f(0)=\frac12\cdot0^4-4\cdot0^2+6=6$. Er lautet $S_y(0\mid6)$.

Für die Abszissenachse löst man $f(x)=0$.

$$
\begin{aligned}
\tfrac12 x^4-4x^2+6&=0 &&\mid \cdot2\\
x^4-8x^2+12&=0 &&\mid u=x^2\\
u^2-8u+12&=0\\
(u-2)(u-6)&=0.
\end{aligned}
$$

Es folgt $u=2$ oder $u=6$. Beide Werte sind positiv. Die Rücksubstitution ergibt

$$
\begin{aligned}
x^2=2 &\iff x=\pm\sqrt{2},\\
x^2=6 &\iff x=\pm\sqrt{6}.
\end{aligned}
$$

Die Schnittpunkte mit der Abszissenachse sind von links nach rechts $(-\sqrt{6}\mid0)$, $(-\sqrt{2}\mid0)$, $(\sqrt{2}\mid0)$ und $(\sqrt{6}\mid0)$.
*****************

@resetter

@ADetails(`5=BE;Gleichung, Kurvendiskussion, Nullstellen, Substitution`)

</div>

<div class="flex-child">

__$d)\;\;$__ **Berechne** die Extrempunkte und **bestimme** ihre Art. Ordne die beiden Tiefpunkte von links nach rechts.

<!-- data-hint-button="1" data-solution-button="3" -->
$T_1($ [[ -2 ]] @canvas $\,\mid\,$ [[ -2 ]] @canvas $)$, $H($ [[ 0 ]] @canvas $\,\mid\,$ [[ 6 ]] @canvas $)$, $T_2($ [[ 2 ]] @canvas $\,\mid\,$ [[ -2 ]] @canvas $)$
@Algebrite.check(`[-2;-2;0;6;2;-2]`)
[[?]] @Explain
*****************
Bilde und faktorisiere die erste Ableitung.

$$
\begin{aligned}
f'(x)&=2x^3-8x\\
     &=2x(x^2-4)=2x(x-2)(x+2),\\
f'(x)=0&\iff x\in\{-2;0;2\}.
\end{aligned}
$$

Mit $f''(x)=6x^2-8$ lässt sich die Art der Extrempunkte bestimmen.

$$
\begin{aligned}
f''(0)&=6\cdot0^2-8=-8<0,\\
f''(\pm2)&=6\cdot4-8=16>0.
\end{aligned}
$$

Bei $x=0$ liegt ein Hochpunkt vor, bei $x=-2$ und $x=2$ je ein Tiefpunkt. Setze die Abszissen in $f$ ein.

$$
\begin{aligned}
f(0)&=6,\\
f(\pm2)&=\frac12\cdot16-4\cdot4+6=-2.
\end{aligned}
$$

Damit gilt $T_1(-2\mid-2)$, $H(0\mid6)$ und $T_2(2\mid-2)$.
*****************

@resetter

@ADetails(`5=BE;Gleichung, Kurvendiskussion, Extrempunkte`)

</div>

</section>

<section class="dynFlex" data-basis="48%" data-min="30%">

<div class="flex-child">

__$e)\;\;$__ **Berechne** die Wendepunkte und gib sie von links nach rechts an.

<!-- data-hint-button="1" data-solution-button="3" -->
$W_1($ [[ -2/sqrt(3) ]] @canvas $\,\mid\,$ [[ 14/9 ]] @canvas $)$, $W_2($ [[ 2/sqrt(3) ]] @canvas $\,\mid\,$ [[ 14/9 ]] @canvas $)$
@Algebrite.check(`[-2/sqrt(3);14/9;2/sqrt(3);14/9]`)
[[?]] @Explain
*****************
Für die Wendestellen löst man $f''(x)=0$.

$$
\begin{aligned}
6x^2-8&=0 &&\mid +8\\
6x^2&=8 &&\mid :6\\
x^2&=\frac43\\
x&=\pm\frac{2}{\sqrt{3}}.
\end{aligned}
$$

Mit der dritten Ableitung folgt

$$
f'''\left(\pm\frac{2}{\sqrt{3}}\right)
=12\cdot\left(\pm\frac{2}{\sqrt{3}}\right)
=\pm8\sqrt{3}\ne0.
$$

Beide Stellen sind daher Wendestellen. Da an beiden Stellen $x^2=\frac43$ und $x^4=\frac{16}{9}$ gilt, erhält man

$$
\begin{aligned}
f\left(\pm\frac{2}{\sqrt{3}}\right)
&=\frac12\cdot\frac{16}{9}-4\cdot\frac43+6\\
&=\frac89-\frac{48}{9}+\frac{54}{9}
=\frac{14}{9}.
\end{aligned}
$$

Die Wendepunkte lauten

$$
W_1\left(-\frac{2}{\sqrt{3}}\;\middle|\;\frac{14}{9}\right),
\quad
W_2\left(\frac{2}{\sqrt{3}}\;\middle|\;\frac{14}{9}\right).
$$
*****************

@resetter

@ADetails(`4=BE;Wurzeln, Gleichung, Kurvendiskussion, Wendepunkte`)

</div>

<div class="flex-child">

__$f)\;\;$__ **Untersuche** die Monotonie und **wähle** die Folge von links nach rechts. Die Extremstellen trennen die vier Intervalle.

<!-- data-hint-button="1" data-solution-button="3" -->
[(X)] streng fallend, streng steigend, streng fallend, streng steigend
[( )] streng steigend, streng fallend, streng steigend, streng fallend
[( )] streng fallend, streng fallend, streng steigend, streng steigend
[( )] streng steigend, streng steigend, streng fallend, streng fallend
[[?]] @Explain
*****************
Die Nullstellen von $f'(x)=2x(x-2)(x+2)$ teilen die Abszissenachse in vier Intervalle. Die stetige Ableitung hat innerhalb jedes dieser Intervalle ein festes Vorzeichen. Eine Stichprobe je Intervall ergibt

$$
\begin{array}{c|rrrr}
x&-3&-1&1&3\\
\hline
f'(x)&-30&6&-6&30\\
\text{Vorzeichen}&-&+&-&+
\end{array}
$$

Beispielsweise ist $f'(-3)=2(-3)(-5)(-1)=-30$. Aus der Vorzeichenfolge folgt

$$
\begin{aligned}
f'(x)<0 &\quad\text{für }x\in\left]-\infty;-2\right[\cup\left]0;2\right[,\\
f'(x)>0 &\quad\text{für }x\in\left]-2;0\right[\cup\left]2;+\infty\right[.
\end{aligned}
$$

Von links nach rechts fällt, steigt, fällt und steigt $f$ jeweils streng monoton.
*****************

@resetter

@ADetails(`3=BE;Negative Zahlen, Kurvendiskussion, Monotonie`)

</div>

<div class="flex-child">

__$g)\;\;$__ **Untersuche** die Krümmung und **wähle** die Folge von links nach rechts. Die Wendestellen trennen die drei Intervalle.

<!-- data-hint-button="1" data-solution-button="3" -->
[( )] rechtsgekrümmt, linksgekrümmt, rechtsgekrümmt
[( )] linksgekrümmt, linksgekrümmt, rechtsgekrümmt
[( )] rechtsgekrümmt, rechtsgekrümmt, linksgekrümmt
[(X)] linksgekrümmt, rechtsgekrümmt, linksgekrümmt
[[?]] @Explain
*****************
Löse die Ungleichungen für $f''(x)=6x^2-8$.

$$
\begin{aligned}
f''(x)>0
&\iff 6x^2>8
\iff |x|>\frac{2}{\sqrt{3}},\\
f''(x)<0
&\iff 6x^2<8
\iff |x|<\frac{2}{\sqrt{3}}.
\end{aligned}
$$

Zur Kontrolle gilt $f''(-2)=16$, $f''(0)=-8$ und $f''(2)=16$. Der Graph ist links und rechts der beiden Wendestellen linksgekrümmt. Zwischen ihnen ist er rechtsgekrümmt.
*****************

@resetter

@ADetails(`3=BE;Negative Zahlen, Kurvendiskussion, Krümmung`)

</div>

</section>

__$h)\;\;$__ **Skizziere** den Graphen anhand deiner Ergebnisse. Trage die Achsenschnittpunkte, Extrempunkte und Wendepunkte in dein Koordinatensystem ein.

<details>
<summary>Musterlösung zur Skizze (3 BE)</summary>

Für die Skizze lassen sich die Ordinaten aus den vorherigen Teilaufgaben zusammenstellen.

$$
\begin{array}{c|ccccc}
x & 0 & \pm\frac{2}{\sqrt{3}} & \pm\sqrt{2} & \pm2 & \pm\sqrt{6}\\
\hline
f(x) & 6 & \frac{14}{9} & 0 & -2 & 0
\end{array}
$$

Die Punkte bei $x=0$ und $x=\pm2$ haben waagerechte Tangenten, weil $f'(0)=f'(\pm2)=0$. Zwischen den Extrempunkten verläuft die Kurve gemäß der Vorzeichenfolge $-,+,-,+$ von $f'$. Bei $x=\pm\frac{2}{\sqrt{3}}$ wechselt sie die Krümmung. Die Achsensymmetrie und die beiden Grenzwerte $+\infty$ legen den Verlauf der äußeren Äste fest.

@CoordinateSystem(`xmin=-4;xmax=4;ymin=-3;ymax=8;width=520;id=PK112A7Loesung;static=1;1;1;0`)
@AxisLabel(`id=PK112A7Loesung;xlabel=x;ylabel=y`)
@PlotFunction(`PK112A7Loesung;f;x^4/2-4*x^2+6;#2071b5`)
@Point(`PK112A7Loesung;N₁;-2.44948974;0;#2071b5;1;fix`)
@Point(`PK112A7Loesung;N₂;-1.41421356;0;#2071b5;1;fix`)
@Point(`PK112A7Loesung;N₃;1.41421356;0;#2071b5;1;fix`)
@Point(`PK112A7Loesung;N₄;2.44948974;0;#2071b5;1;fix`)
@Point(`PK112A7Loesung;T₁;-2;-2;#2071b5;1;fix`)
@Point(`PK112A7Loesung;H;0;6;#2071b5;1;fix`)
@Point(`PK112A7Loesung;T₂;2;-2;#2071b5;1;fix`)
@Point(`PK112A7Loesung;W₁;-1.15470054;1.55555556;#2071b5;1;fix`)
@Point(`PK112A7Loesung;W₂;1.15470054;1.55555556;#2071b5;1;fix`)

Vergleiche die Lage der markierten Punkte, die Symmetrie und den Verlauf zwischen den Punkten mit deiner Skizze.

</details>

## Aufgabe 8: Tangenten durch einen Punkt und Sattelpunkt

__$a)\;\;$__ Der Punkt $P(2\mid-4)$ liegt außerhalb des Graphen von $p$ mit $p(x)=x^3-3x+2$. **Bestimme** die Gleichungen aller Tangenten an den Graphen von $p$, die durch $P$ verlaufen. Ordne die Tangenten nach aufsteigender Abszisse ihrer Berührpunkte.

<!-- data-hint-button="1" data-solution-button="3" -->
$t_1(x)=$ [[ -3*x+2 ]] @canvas, $t_2(x)=$ [[ 24*x-52 ]] @canvas
@Algebrite.check(`[-3*x+2;24*x-52]`)
[[?]] @Explain
*****************
Sei $u$ die Abszisse des Berührpunkts. Da $p'(u)=3u^2-3$ gilt, hat die Tangente dort die Gleichung

$$
\begin{aligned}
t_u(x)&=p'(u)(x-u)+p(u)\\
      &=(3u^2-3)(x-u)+u^3-3u+2\\
      &=(3u^2-3)x-3u^3+3u+u^3-3u+2\\
      &=(3u^2-3)x+2-2u^3.
\end{aligned}
$$

Damit die Tangente durch $P(2\mid-4)$ verläuft, muss $t_u(2)=-4$ gelten.

$$
\begin{aligned}
(3u^2-3)\cdot2+2-2u^3&=-4\\
6u^2-4-2u^3&=-4 &&\mid +4\\
2u^2(3-u)&=0.
\end{aligned}
$$

Das Produkt ist null für $u=0$ oder $u=3$. Für die beiden Berührstellen erhält man

$$
\begin{aligned}
p(0)&=2,\quad p'(0)=-3,\qquad
t_1(x)=-3(x-0)+2=-3x+2,\\
p(3)&=27-9+2=20,\quad p'(3)=27-3=24,\\
t_2(x)&=24(x-3)+20=24x-52.
\end{aligned}
$$

Die Probe ergibt $t_1(2)=-6+2=-4$ und $t_2(2)=48-52=-4$.
*****************

@resetter

@ADetails(`6=BE;Gleichung, Tangente, Punkt-Steigungs-Gleichung`)

__$b)\;\;$__ Gegeben ist die Funktionsschar $q_a(x)=x^3-3x^2+ax+2$ mit $a\in\mathbb{R}$. **Bestimme** $a$ so, dass der Graph von $q_a$ einen Sattelpunkt besitzt, und **berechne** dessen Koordinaten.

<!-- data-hint-button="1" data-solution-button="3" -->
$a=$ [[ 3 ]] @canvas, $S($ [[ 1 ]] @canvas $\,\mid\,$ [[ 3 ]] @canvas $)$
@Algebrite.check(`[3;1;3]`)
[[?]] @Explain
*****************
Ein Sattelpunkt ist ein Wendepunkt mit waagerechter Tangente. Die Ableitungen der Schar lauten

$$
\begin{aligned}
q_a'(x)&=3x^2-6x+a,\\
q_a''(x)&=6x-6,\\
q_a'''(x)&=6.
\end{aligned}
$$

Die notwendige Bedingung für die Wendestelle ergibt $q_a''(x)=0\iff 6x=6\iff x=1$. Wegen $q_a'''(1)=6\ne0$ liegt für jeden Wert von $a$ bei $x=1$ eine Wendestelle vor.

Für eine waagerechte Tangente muss zusätzlich $q_a'(1)=0$ gelten.

$$
q_a'(1)=3\cdot1^2-6\cdot1+a=0
\iff a-3=0\iff a=3.
$$

Mit $q_3(1)=1-3+3+2=3$ erhält man $S(1\mid3)$. Die Probe liefert $q_3'(1)=q_3''(1)=0$ und $q_3'''(1)=6\ne0$.
*****************

@resetter

@ADetails(`5=BE;Gleichung, Wendestellen, Sattelpunkt, Funktionsschar`)

## Aufgabe 9: Kurvendiskussion mit Exponentialterm

Gegeben ist die Funktion

$$
f(x)=(x-1)e^{1-\frac{x}{2}}.
$$

<section class="dynFlex" data-basis="48%" data-min="30%">

<div class="flex-child">

__$a)\;\;$__ **Bestimme** die Schnittpunkte mit den Koordinatenachsen und **begründe**, weshalb es genau eine Nullstelle gibt.

<!-- data-hint-button="1" data-solution-button="3" -->
$S_y(0\mid$ [[ -e ]] @canvas $)$, $S_x($ [[ 1 ]] @canvas $\mid0)$
@Algebrite.check(`[-e;1]`)
[[?]] @Explain
*****************
Für die Ordinatenachse setzt man $x=0$ ein.

$$
f(0)=(0-1)e^{1-\frac02}=-e.
$$

Damit ergibt sich $S_y(0\mid-e)$. Für die Abszissenachse gilt

$$
\begin{aligned}
f(x)=0
&\iff (x-1)e^{1-\frac{x}{2}}=0\\
&\iff x-1=0\iff x=1,
\end{aligned}
$$

denn $e^{1-\frac{x}{2}}>0$ für jedes reelle $x$. Die Probe liefert $f(1)=0\cdot e^{\frac12}=0$. Der einzige Schnittpunkt mit der Abszissenachse ist $S_x(1\mid0)$.
*****************

@resetter

@ADetails(`3=BE;Gleichung, Kurvendiskussion, Achsenschnittpunkte`)

</div>

<div class="flex-child">

__$b)\;\;$__ **Bestimme** die ersten beiden Ableitungen und klammere jeweils den Exponentialfaktor aus.

<!-- data-hint-button="1" data-solution-button="3" -->
$f'(x)=$ [[ 1/2*(3-x)*e^(1-x/2) ]] @canvas, $f''(x)=$ [[ 1/4*(x-5)*e^(1-x/2) ]] @canvas
@Algebrite.check(`[1/2*(3-x)*e^(1-x/2);1/4*(x-5)*e^(1-x/2)]`)
[[?]] @Explain
*****************
Schreibe $f(x)=(x-1)v(x)$ mit $v(x)=e^{1-\frac{x}{2}}$. Für den Exponentialfaktor gilt mit der Kettenregel

$$
v'(x)=e^{1-\frac{x}{2}}\cdot\left(-\frac12\right)
=-\frac12v(x).
$$

Die erste Ableitung ergibt sich aus der Produktregel.

$$
\begin{aligned}
f'(x)&=1\cdot v(x)+(x-1)v'(x)\\
     &=v(x)-\frac12(x-1)v(x)\\
     &=\left(1-\frac12(x-1)\right)v(x)\\
     &=\frac12(3-x)e^{1-\frac{x}{2}}.
\end{aligned}
$$

Wende die Produktregel erneut an.

$$
\begin{aligned}
f''(x)&=-\frac12v(x)+\frac12(3-x)v'(x)\\
      &=-\frac12v(x)-\frac14(3-x)v(x)\\
      &=\frac14\bigl(-2-(3-x)\bigr)v(x)\\
      &=\frac14(x-5)e^{1-\frac{x}{2}}.
\end{aligned}
$$
*****************

@resetter

@ADetails(`4=BE;Terme, Ableitungen, Produktregel, Kettenregel`)

</div>

<div class="flex-child">

__$c)\;\;$__ **Berechne** den Extrempunkt und den Wendepunkt. **Bestimme** die Art des Extrempunkts auf deinem Rechenblatt und gib die Koordinaten exakt an.

<!-- data-hint-button="1" data-solution-button="3" -->
Extrempunkt $E($ [[ 3 ]] @canvas $\,\mid\,$ [[ 2*e^(-1/2) ]] @canvas $)$, Wendepunkt $W($ [[ 5 ]] @canvas $\,\mid\,$ [[ 4*e^(-3/2) ]] @canvas $)$
@Algebrite.check(`[3;2*e^(-1/2);5;4*e^(-3/2)]`)
[[?]] @Explain
*****************
Der Exponentialfaktor ist auf ganz $\mathbb{R}$ positiv. Für den Extrempunkt gilt daher

$$
\begin{aligned}
f'(x)=0
&\iff \frac12(3-x)e^{1-\frac{x}{2}}=0\\
&\iff 3-x=0\iff x=3.
\end{aligned}
$$

Setze $x=3$ in $f''$ und $f$ ein.

$$
\begin{aligned}
f''(3)&=\frac14(3-5)e^{1-\frac32}
       =-\frac12e^{-\frac12}<0,\\
f(3)&=(3-1)e^{1-\frac32}=2e^{-\frac12}.
\end{aligned}
$$

Damit liegt der Hochpunkt $H(3\mid2e^{-\frac12})$ vor.

Für den Wendepunkt gilt

$$
f''(x)=0\iff x-5=0\iff x=5.
$$

Zur Probe differenziert man $f''$ nochmals.

$$
\begin{aligned}
f'''(x)&=\left(\frac14-\frac18(x-5)\right)e^{1-\frac{x}{2}}\\
       &=\frac18(7-x)e^{1-\frac{x}{2}},\\
f'''(5)&=\frac14e^{-\frac32}\ne0,\\
f(5)&=(5-1)e^{1-\frac52}=4e^{-\frac32}.
\end{aligned}
$$

Daraus folgt $W(5\mid4e^{-\frac32})$.
*****************

@resetter

@ADetails(`5=BE;Gleichung, Kurvendiskussion, Extrempunkte, Wendepunkte`)

</div>

<div class="flex-child">

__$d)\;\;$__ **Bestimme** die Grenzwerte für $x\to-\infty$ und $x\to+\infty$. **Gib** eine gegebenenfalls vorhandene waagerechte Asymptote **an**.

<!-- data-hint-button="1" data-solution-button="3" -->
[( )] Für $x\to-\infty$ gilt $f(x)\to0$, für $x\to+\infty$ gilt $f(x)\to+\infty$. Die Asymptote ist $y=0$.
[( )] Für $x\to-\infty$ gilt $f(x)\to-\infty$, für $x\to+\infty$ gilt $f(x)\to+\infty$. Es gibt keine waagerechte Asymptote.
[(X)] Für $x\to-\infty$ gilt $f(x)\to-\infty$, für $x\to+\infty$ gilt $f(x)\to0$. Die Asymptote ist $y=0$.
[( )] Beide Grenzwerte sind $0$. Die Asymptote ist $y=0$.
[[?]] @Explain
*****************
Für $x\le0$ gilt $e^{1-\frac{x}{2}}\ge e$. Da $x-1<0$ ist, erhält man

$$
(x-1)e^{1-\frac{x}{2}}\le e(x-1)
\quad\Longrightarrow\quad
\lim_{x\to-\infty}f(x)=-\infty.
$$

Für $x\to+\infty$ schreibt man den Term als Quotienten.

$$
f(x)=\frac{e(x-1)}{e^{x/2}}.
$$

Für $u\ge0$ gilt $e^u\ge1+u$, denn $e^u-1-u$ ist bei $u=0$ null und hat auf $u\ge0$ die Ableitung $e^u-1\ge0$. Mit $u=x/4$ ergibt sich für $x\ge1$

$$
\begin{aligned}
e^{x/2}&=(e^{x/4})^2\ge(1+x/4)^2\ge x^2/16,\\
0\le f(x)&\le\frac{16e(x-1)}{x^2}\le\frac{16e}{x}.
\end{aligned}
$$

Die obere Schranke strebt gegen null. Also gilt $\lim_{x\to+\infty}f(x)=0$. Die Gerade $y=0$ ist rechts eine waagerechte Asymptote.
*****************

@resetter

@ADetails(`3=BE;Potenzen, Kurvendiskussion, Exponentialfunktion, Asymptote`)

</div>

</section>

__$e)\;\;$__ **Gib** den Definitionsbereich $\mathbb{D}_f$ und den Wertebereich $\mathbb{W}_f$ **an**.

<!-- data-hint-button="1" data-solution-button="3" -->
$\mathbb{D}_f=$ [[($\mathbb{R}$)|$\left]0;+\infty\right[$|$\left[1;+\infty\right[$]], $\mathbb{W}_f=$ [[$\mathbb{R}$|($\left]-\infty;2e^{-\frac12}\right]$)|$\left[0;2e^{-\frac12}\right]$]]
[[?]] @Explain
*****************
Das Polynom $x-1$ und der Exponentialterm $e^{1-\frac{x}{2}}$ sind für alle reellen $x$ definiert. Also gilt $\mathbb{D}_f=\mathbb{R}$.

Weil $e^{1-\frac{x}{2}}>0$ ist, hat $f'(x)=\frac12(3-x)e^{1-\frac{x}{2}}$ für $x<3$ ein positives und für $x>3$ ein negatives Vorzeichen. Der größte Wert ist damit

$$
f(3)=(3-1)e^{1-\frac32}=2e^{-\frac12}.
$$

Wegen $\lim_{x\to-\infty}f(x)=-\infty$ und der Stetigkeit von $f$ nimmt die Funktion jeden kleineren Wert an. Somit gilt

$$
\mathbb{W}_f
=\left\{y\in\mathbb{R}\mid y\le2e^{-\frac12}\right\}
=\left]-\infty;2e^{-\frac12}\right].
$$
*****************

@resetter

@ADetails(`2=BE;Mengen, Definitionsbereich, Wertebereich`)

__$f)\;\;$__ **Untersuche** die Symmetrie zur Ordinatenachse und zum Ursprung, die Monotonie und die Krümmung. **Wähle** die richtige Aussage aus.

<!-- data-hint-button="1" data-solution-button="3" -->
[( )] Der Graph ist achsensymmetrisch zur Ordinatenachse. Er fällt bis $x=3$ und steigt danach. Bei $x=5$ wechselt er von Rechts- zu Linkskrümmung.
[(X)] Der Graph hat keine der beiden Symmetrien. Er steigt bis $x=3$ und fällt danach. Bei $x=5$ wechselt er von Rechts- zu Linkskrümmung.
[( )] Der Graph ist punktsymmetrisch zum Ursprung. Er steigt bis $x=3$ und fällt danach. Bei $x=5$ wechselt er von Links- zu Rechtskrümmung.
[( )] Der Graph hat keine der beiden Symmetrien. Er steigt bis $x=5$ und fällt danach. Bei $x=3$ wechselt er von Rechts- zu Linkskrümmung.
[[?]] @Explain
*****************
Ein Vergleich der Funktionswerte ergibt

$$
\begin{aligned}
f(1)&=(1-1)e^{1-\frac12}=0,\\
f(-1)&=(-1-1)e^{1+\frac12}=-2e^{\frac32}\ne0.
\end{aligned}
$$

Da der Gegenpunkt zu $S_x(1\mid0)$ bei beiden Spiegelungen $(-1\mid0)$ wäre, scheiden beide Symmetrien aus.

Für Monotonie und Krümmung entscheidet das Vorzeichen der jeweiligen linearen Faktoren, weil $e^{1-\frac{x}{2}}$ positiv ist.

$$
\begin{aligned}
f'(x)>0&\iff 3-x>0\iff x<3,\\
f'(x)<0&\iff 3-x<0\iff x>3,\\[4pt]
f''(x)<0&\iff x-5<0\iff x<5,\\
f''(x)>0&\iff x-5>0\iff x>5.
\end{aligned}
$$

Folglich steigt $f$ bis $x=3$ streng monoton und fällt danach streng monoton. Bei $x=5$ wechselt der Graph von Rechts- zu Linkskrümmung.
*****************

@resetter

@ADetails(`4=BE;Negative Zahlen, Kurvendiskussion, Symmetrie, Monotonie, Krümmung`)

## Aufgabe 10: Abkühlung eines Getränks

Ein heißes Getränk kühlt bei einer Raumtemperatur von $21\,^\circ\mathrm{C}$ ab. Das Modell für die ersten $25$ Minuten lautet

$$
T(t)=21+57e^{-0{,}15t},\qquad 0\le t\le25,
$$

wobei $t$ die seit Beginn der Messung verstrichene Zeit in Minuten und $T(t)$ den Temperaturwert in Grad Celsius angibt.

__$a)\;\;$__ **Berechne** die Temperatur zu Beginn der Messung und **erkläre** auf deinem Rechenblatt, was der Faktor $57$ beschreibt.

<!-- data-hint-button="1" data-solution-button="3" -->
$T(0)=$ [[ 78 ]] @canvas (in Grad Celsius)
@Algebrite.check(`78`)
[[?]] @Explain
*****************
Zu Beginn der Messung ist $t=0$.

$$
\begin{aligned}
T(0)&=21+57e^{-0{,}15\cdot0}\\
    &=21+57\cdot1=78,\\
T(0)-21&=78-21=57.
\end{aligned}
$$

Die Anfangstemperatur beträgt $78\,^\circ\mathrm{C}$. Der Faktor $57$ beschreibt den anfänglichen Temperaturunterschied zur Raumtemperatur von $57\,\mathrm{K}$.
*****************

@resetter

@ADetails(`2=BE;Potenzen, Funktionswerte, Modellierung`)

__$b)\;\;$__ **Berechne**, um wie viel Prozent der Temperaturunterschied zur Raumtemperatur innerhalb von fünf Minuten abnimmt. **Begründe**, warum der Prozentsatz für jeden Fünfminutenabschnitt im Modellzeitraum gleich ist. Runde den Zahlenwert auf zwei Nachkommastellen.

<!-- data-hint-button="1" data-solution-button="3" -->
Prozentuale Abnahme $\approx$ [[ 52.76 ]] @canvas $\%$
@Algebrite.check2(`52.7633447259`,`0.005`, units=0)
[[?]] @Explain
*****************
Der Zahlenwert des Temperaturunterschieds in Kelvin ist

$$
\Delta T(t)=T(t)-21=57e^{-0{,}15t}.
$$

Ein Fünfminutenabschnitt beginnt im Modell zwischen $t=0$ und $t=20$. Für jedes solche $t$ erhält man denselben Faktor.

$$
\begin{aligned}
\frac{\Delta T(t+5)}{\Delta T(t)}
&=\frac{57e^{-0{,}15(t+5)}}{57e^{-0{,}15t}}\\
&=e^{-0{,}15t-0{,}75+0{,}15t}\\
&=e^{-0{,}75}.
\end{aligned}
$$

Der relative Anteil, um den die Differenz abnimmt, ergibt sich aus

$$
\begin{aligned}
\frac{\Delta T(t)-\Delta T(t+5)}{\Delta T(t)}
&=1-e^{-0{,}75}\\
&\approx0{,}527633.
\end{aligned}
$$

Der Unterschied zur Raumtemperatur nimmt somit in jedem Fünfminutenabschnitt um rund $52{,}76\,\%$ ab.
*****************

@resetter

@ADetails(`4=BE;Potenzen, Prozentrechnung, Exponentialfunktion, Modellierung`)

__$c)\;\;$__ **Bestimme** den Zeitpunkt $t_{40}$, zu dem das Getränk laut Modell $40\,^\circ\mathrm{C}$ erreicht. Runde auf zwei Nachkommastellen.

<!-- data-hint-button="1" data-solution-button="3" -->
$t_{40}\approx$ [[ 7.32 ]] @canvas (in Minuten)
@Algebrite.check2(`7.324081924`,`0.005`, units=0)
[[?]] @Explain
*****************
Setze $T(t)=40$ und stelle nach $t$ um.

$$
\begin{aligned}
21+57e^{-0{,}15t}&=40 &&\mid -21\\
57e^{-0{,}15t}&=19 &&\mid :57\\
e^{-0{,}15t}&=\frac{19}{57}=\frac13 &&\mid \ln\\
-0{,}15t&=\ln\left(\frac13\right)=-\ln(3)
  &&\mid :(-0{,}15)\\
t&=\frac{\ln(3)}{0{,}15}=\frac{20}{3}\ln(3).
\end{aligned}
$$

Die Probe mit dem exakten Zeitpunkt $t_{40}=\frac{20}{3}\ln(3)$ ergibt

$$
\begin{aligned}
T(t_{40})&=21+57e^{-\ln(3)}\\
         &=21+\frac{57}{3}=40.
\end{aligned}
$$

Nach etwa $7{,}32\,\mathrm{min}$ erreicht das Getränk $40\,^\circ\mathrm{C}$. Der Zeitpunkt liegt im Modellzeitraum. Da $t\mapsto e^{-0{,}15t}$ streng monoton fällt, erreicht das Modell diese Temperatur genau einmal.
*****************

@resetter

@ADetails(`4=BE;Logarithmus, Gleichung, Exponentialfunktion, Modellierung`)

__$d)\;\;$__ **Berechne** die momentane Änderungsrate zum Zeitpunkt $t_{40}$ in $\mathrm{K}/\mathrm{min}$. **Deute** Vorzeichen und Betrag im Sachzusammenhang. Gib den Zahlenwert auf zwei Nachkommastellen an.

<!-- data-hint-button="1" data-solution-button="3" -->
$T'(t_{40})=$ [[ -2.85 ]] @canvas (in $\mathrm{K}/\mathrm{min}$)
@Algebrite.check2(`-2.85`,`0.005`, units=0)
[[?]] @Explain
*****************
Differenziere den Exponentialterm mit der Kettenregel.

$$
\begin{aligned}
T'(t)&=0+57\cdot e^{-0{,}15t}\cdot(-0{,}15)\\
     &=-8{,}55e^{-0{,}15t}.
\end{aligned}
$$

Zum Zeitpunkt $t_{40}$ gilt $e^{-0{,}15t_{40}}=\frac13$. Setze den exakten Wert ein.

$$
T'(t_{40})=-8{,}55\cdot\frac13=-2{,}85.
$$

Die momentane Änderungsrate beträgt $-2{,}85\,\mathrm{K}/\mathrm{min}$. Das Vorzeichen zeigt, dass die Temperatur sinkt. Der Betrag $2{,}85\,\mathrm{K}/\mathrm{min}$ gibt an, wie schnell das Getränk genau zu diesem Zeitpunkt abkühlt.
*****************

@resetter

@ADetails(`4=BE;Einheiten, Negative Zahlen, Kettenregel, Änderungsrate, Modellierung`)

## Bearbeitungsstand sichern und auswerten

Mit der Abgabefunktion kannst du einen Link zu deinem aktuellen Bearbeitungsstand erzeugen. Die Auswertung zeigt dir die Ergebnisse der automatischen Selbstchecks. Vergleiche deine Rechenwege, Begründungen und die Skizze mit den Musterlösungen.

@Abgabe

@Auswertung
