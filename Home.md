<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Cómo se juega</h1>
<p><a href="https://claude.ai/chat/Home">← Inicio</a> · <a href="https://claude.ai/chat/How-to-play">English</a></p>
<p>CRIMESIGHT transcurre en <strong>V221B</strong>, una simulación de una mansión aislada por una tormenta de nieve. Dentro
hay seis personajes (Agatha, Berkeley, Catherine, Dorothy, Ellery y Freeman). Ninguno de ellos es tuyo:
<strong>los dos bandos dan órdenes a los mismos personajes</strong>.</p>
<h2>El objetivo de cada bando</h2>

Bando | Quién | Gana si…
-- | -- | --
Sherlock | Sherlock y Watson | El objetivo sigue vivo cuando llega el rescate, o se detiene al asesino tras un ataque fallido.
Moriarty | Moriarty e Irene | El asesino mata al objetivo.


<p>Los personajes con hambre o heridas <strong>no pueden ser controlados por nadie</strong> (ni por Moriarty), así que es
poco probable que sean el asesino. Los que están mal también bajan en el orden de actuación.</p>
<h2>El ataque de Moriarty y el último turno</h2>
<ul>
<li><strong>Atacar</strong> es una orden que solo puede dar Moriarty, y solo al asesino. El asesino persigue al objetivo
corriendo: siempre lo alcanza si puede llegar.</li>
<li>Si el ataque se cumple con las tres condiciones, gana Moriarty.</li>
<li>Si falla, <strong>el asesino queda al descubierto</strong> y empieza el <strong>último turno</strong>. En él Moriarty tiene
<strong>1 orden más</strong>. Si el objetivo sobrevive a ese turno, Sherlock detiene al asesino y gana.</li>
</ul>
<h2>Las deducciones de Sherlock</h2>
<ul>
<li>Al final de cada día, Sherlock analiza los datos y descarta parejas de asesino y objetivo.</li>
<li>Su análisis solo detecta si el asesino está <strong>a 3 áreas o menos</strong> del objetivo.</li>
<li>Arriba a la derecha ves la <strong>probabilidad</strong> de que cada personaje sea el asesino. Un icono <strong>rojo</strong> marca
a un posible asesino; uno <strong>azul</strong>, a una posible víctima.</li>
<li>Pasa el cursor sobre un retrato para ver quién podría ser su asesino si ese personaje fuera el objetivo.</li>
</ul>
<h2>Al terminar</h2>
<p>Al final de la partida hay una <strong>deducción final</strong>: el bando de Sherlock elige quién cree que es el asesino
(acertar da puntos) y Moriarty señala a alguien para despistar. Después ves el resultado y los puntos
ganados. Los puntos que da Revival están en el
<a href="https://github.com/Amras95/crimesight-revival#qu%C3%A9-funciona">README</a>.</p>
<p>Siguiente: <strong>[[Controles]]</strong>.</p></body></html><!--EndFragment-->
</body>
</html># Cómo se juega

[[← Inicio](https://claude.ai/chat/Home)](Home) · [[English](https://claude.ai/chat/How-to-play)](How-to-play)

CRIMESIGHT transcurre en **V221B**, una simulación de una mansión aislada por una tormenta de nieve. Dentro
hay seis personajes (Agatha, Berkeley, Catherine, Dorothy, Ellery y Freeman). Ninguno de ellos es tuyo:
**los dos bandos dan órdenes a los mismos personajes**.

## El objetivo de cada bando

| Bando | Quién | Gana si… |
|---|---|---|
| **Sherlock** | Sherlock y Watson | El objetivo sigue vivo cuando llega el rescate, o se detiene al asesino tras un ataque fallido. |
| **Moriarty** | Moriarty e Irene | El asesino mata al objetivo. |

Al empezar, Moriarty (e Irene) saben quién es el **asesino** y quién es el **objetivo**. Sherlock y Watson
no: tienen que deducirlo viendo cómo se mueven los personajes.

## Las tres condiciones del asesinato

El asesino solo puede matar al objetivo si se cumplen **las tres** a la vez:

1. **El asesino tiene un arma.**
2. **El asesino y el objetivo están en la misma área** (un área es una casilla de una habitación).
3. **No hay testigos**: nadie más en la habitación ni en la línea de visión. Una habitación es un espacio
   separado de los demás por puertas.

Para el bando de Sherlock hay dos formas de impedirlo: mantener al objetivo lejos del asesino, o asegurarse
de que siempre haya alguien más con él. Ojo: un personaje con la visión dañada (en estado crítico, o a
oscuras en un apagón) **no cuenta como testigo**.

Estas condiciones se ven en cualquier momento en la esquina superior izquierda durante la partida.

## Días y turnos

- Cada **día** se divide en **mañana, tarde y noche**, y cada parte es un turno.
- Arriba a la izquierda ves el día y cuántos turnos faltan para el **rescate**. Si el objetivo sobrevive
  hasta entonces, gana Sherlock.
- Al **final de cada día** los personajes comen (si tienen comida) y Sherlock hace sus **deducciones**.

Cada turno tiene estas fases:

1. **Órdenes (fase de mando):** todos los jugadores dan sus órdenes a la vez, con tiempo límite.
   Pulsa **Finalizar turno** cuando termines.
2. **Acción:** los personajes ejecutan las órdenes uno tras otro, en el orden de los retratos de arriba
   (de izquierda a derecha).
3. **Amenaza:** pueden aparecer perros salvajes, fugas de gas y otros sucesos.

## Dar órdenes

- Haz clic en un **personaje** y después en la **casilla** a la que quieras que vaya. Aparecen botones con
  lo que puede hacer allí: **Moverse**, **Buscar** en un punto de interés, coger un objeto, usar comida o
  medicamentos, reparar algo…
- Un personaje se mueve como máximo **3 áreas** por turno. Si se mueve 3, queda **fatigado** y en el turno
  siguiente solo puede moverse 2.
- Puedes cambiar una orden volviendo a seleccionar al personaje, o cancelarla con la **X** de la parte de
  arriba. Una vez que confirmas con **Finalizar turno**, ya no se puede cambiar.
- **Los personajes a los que nadie da órdenes actúan por su cuenta.**

Cuántos personajes puede ordenar cada uno por turno: **Sherlock 3** (repartidos si hay varios Sherlocks),
**Moriarty 2**, **Irene 1** y **Watson 1**.

### Conflictos de órdenes

Si dos jugadores dan órdenes al mismo personaje:

- **Moriarty gana siempre.** El personaje hace lo que dice Moriarty y Sherlock ve que su orden se ha
  ignorado.
- **Moriarty no tiene poder sobre el objetivo.** Así que, si un personaje obedece a Moriarty en vez de a
  ti, **ese personaje no es el objetivo**. Esta es una de las pistas más importantes del juego.
- **Irene** gana a Sherlock y a Watson, pero **sin que se note**.
- Entre jugadores del mismo bando (por ejemplo, dos Sherlocks) se decide al azar.

## Estados de los personajes

| Estado | Qué pasa | Cómo se quita |
|---|---|---|
| **Hambre** | −1 al movimiento. | Comer: quien tiene comida la consume al final del día. |
| **Herida** | Lo baja en el orden de actuación. | Un medicamento. |
| **Fatiga** | Tras moverse 3 áreas, solo puede moverse 2 el turno siguiente. | Se va sola al turno siguiente. |
| **Crítico** | Dos o más estados a la vez: se mueve 1 área y apenas ve. **No sirve de testigo.** | Quitarle los estados. |

Los personajes con hambre o heridas **no pueden ser controlados por nadie** (ni por Moriarty), así que es
poco probable que sean el asesino. Los que están mal también bajan en el orden de actuación.

## El ataque de Moriarty y el último turno

- **Atacar** es una orden que solo puede dar Moriarty, y solo al asesino. El asesino persigue al objetivo
  corriendo: siempre lo alcanza si puede llegar.
- Si el ataque se cumple con las tres condiciones, gana Moriarty.
- Si falla, **el asesino queda al descubierto** y empieza el **último turno**. En él Moriarty tiene
  **1 orden más**. Si el objetivo sobrevive a ese turno, Sherlock detiene al asesino y gana.

## Las deducciones de Sherlock

- Al final de cada día, Sherlock analiza los datos y descarta parejas de asesino y objetivo.
- Su análisis solo detecta si el asesino está **a 3 áreas o menos** del objetivo.
- Arriba a la derecha ves la **probabilidad** de que cada personaje sea el asesino. Un icono **rojo** marca
  a un posible asesino; uno **azul**, a una posible víctima.
- Pasa el cursor sobre un retrato para ver quién podría ser su asesino si ese personaje fuera el objetivo.

## Al terminar

Al final de la partida hay una **deducción final**: el bando de Sherlock elige quién cree que es el asesino
(acertar da puntos) y Moriarty señala a alguien para despistar. Después ves el resultado y los puntos
ganados. Los puntos que da Revival están en el
[[README](https://github.com/Amras95/crimesight-revival#qu%C3%A9-funciona)](https://github.com/Amras95/crimesight-revival#qué-funciona).

Siguiente: **[[Controles]]**.