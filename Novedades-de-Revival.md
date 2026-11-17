# Novedades de Revival

[← Inicio](https://github.com/Amras95/crimesight-revival/wiki/Home) · [English](https://github.com/Amras95/crimesight-revival/wiki/Revival-features)

Todo lo que CRIMESIGHT Revival añade o cambia respecto al juego original. La lista de cambios de cada
versión está en el [CHANGELOG](https://github.com/Amras95/crimesight-revival/blob/main/CHANGELOG.md), y el
lanzador te la enseña antes de actualizar.

## El lanzador

- **Cuatro formas de jugar:** solo contra la IA, ser anfitrión para tus amigos, unirte a un amigo o entrar
  en un servidor propio con contraseña.
- **Se actualiza cuando tú quieras:** al abrirlo te enseña las novedades de la versión nueva y eliges
  «Actualizar ahora» o «Ahora no».
- **Tu progreso es tuyo:** partidas, victorias y puntos se guardan en tu PC. Puedes exportarlos a un archivo
  `.csrsave` o hacer copia automática en OneDrive, Google Drive o Dropbox.
- **En tu idioma:** los 11 idiomas del juego.
- **Windows y Linux / Steam Deck** (este último, en pruebas).

## Jugar con mando

Revival añade controles con mando (Xbox, PlayStation, Switch, Steam Deck…): el stick izquierdo mueve el
cursor, A y B hacen clic, la cámara va con el stick derecho, los bumpers y los gatillos, y Start finaliza el
turno. Todos los botones, en [Controles](https://github.com/Amras95/crimesight-revival/wiki/Mando).
Necesita la recarga en caliente (BepInEx).

## IA para todos los papeles

- Sherlock, Moriarty, Irene y Watson pueden ser IA, con tres dificultades. En la sala, expulsar a una IA
  cambia su dificultad (Normal → Difícil → Fácil → hueco libre).
- Las IA de tu bando **te avisan con un indicador** de qué personajes van a mover cada turno, así sabes qué
  hace tu compañero.
- Si les dices que un personaje lo llevas tú («Yo controlaré a…»), lo dejan en paz y te contestan
  **«Entendido»**. Además, una orden tuya nunca la pisa la IA de tu propio bando.
- **Contestan a tus stickers** con el mismo («Hola» → «Hola»), para que no parezca que juegas solo. Si el
  tuyo es de pago o de un mod, contestan con uno gratuito al azar.

## Ayudas en solitario para Irene y Watson

Irene y Watson solo mueven a un personaje, así que en solitario dependes mucho de tu compañero IA. Cuando
eres la única persona de la sala:

- **Tu compañero IA juega en Difícil**, aunque la sala esté en Normal (en la partida sale como
  «(Difícil)»). Los rivales siguen en el nivel que elijas.
- **Con Irene, das instrucciones a Moriarty:**
  1. Pon el **sticker** de Irene **«¡Aquí tienes a tu asesino!»** sobre un personaje. Moriarty lo moverá
     este turno y te contesta «Entendido». Si el sticker no cae justo encima, cuenta el personaje más
     cercano.
  2. Justo después, pon el indicador de Irene **«Moverse»** en el **suelo**, donde quieras que vaya. Si no
     pones ninguno, Moriarty lo mueve a su manera.
  3. Puedes hacerlo con **dos personajes por turno** (sticker y «Moverse» para cada uno) mientras tú
     controlas el tuyo.
  4. **Para matar:** sticker sobre el **asesino** y «Moverse» en la **casilla de la víctima**. Si lleva arma
     y llega este turno, **ataca**. Comprueba antes que no hay testigos: Moriarty hace lo que le pides
     aunque los haya.
  5. Si no le das órdenes, Moriarty juega solo y **ataca por su cuenta** cuando puede hacerlo sin que le
     vean.
  6. **«Yo controlaré a…»** sobre un personaje: Moriarty no lo toca este turno.
- **Con Watson, guías a Sherlock:** pon **«Sospecho que es el asesino»** sobre alguien y Sherlock apartará
  de él a quien esté en su habitación, turno tras turno. Con **«No creo que sea el asesino»** sobre el
  mismo personaje, lo olvida.

En partidas con más personas no cambia nada: ahí tu compañero eres tú… o tu amigo.

## Salir de una partida y entrenamiento

- **Rendirse para salir:** si eres la única persona de la sala (contra IAs o en el entrenamiento), en los
  ajustes de la partida (la llave inglesa, arriba a la derecha) siempre tienes el botón **«Rendirse»**, con
  cualquier papel y desde el primer turno. Te lleva a los resultados y de vuelta a la sala; cuenta como
  derrota. Con más personas sigue como en el original: solo Moriarty y a partir del turno 4.
- **Entrenamiento en solitario** (menú del juego): funciona, y Moriarty mueve al asesino y mata como en el
  original, aunque no esté en la lista de jugadores.

## Mods: stickers y avatares

- Añade **tus propios stickers y avatares** desde el lanzador (Mods), a partir de cualquier imagen. Una
  lámina con varios stickers se separa sola y se les quita el fondo.
- Los avatares hechos con una foto **llenan el marco** que elijas en el juego, sin huecos: si la imagen se
  corta por un lado, se continúa hasta el borde sin deformar la cara.
- Se **comparten con la sala**: quien se une se descarga los del anfitrión, y tú puedes ofrecer los tuyos.
- Nunca tocan los stickers ni avatares originales, tampoco los de pago.
- Con la **recarga en caliente** (BepInEx, opcional) los cambios se ven sin reiniciar el juego.

## Creador de escenarios

En **Mods → Creador de escenarios** recolocas las habitaciones de un escenario del juego y lo guardas
como uno nuevo:

- Mueve, gira, quita o repite habitaciones; cambia puertas por muebles o pasadizos; elige por qué ventanas
  entran los perros, dónde hay gas y dónde empiezan los personajes. El creador avisa de lo que impediría
  jugar el escenario.
- **Prueba rápida:** lo ves en el juego en el «Escenario de pruebas (CSR)» sin guardarlo.
- Cada escenario guardado aparece en la **lista de escenarios del juego** con su nombre, y su nombre sale
  en el título del caso al empezar. Los originales no se tocan.
- Hasta **20 activados** a la vez; los desactivados conservan su diseño.
- **Exportar / Importar** como archivos `.csrstage` para compartirlos.
- En una sala, todos reciben los escenarios del anfitrión. Si alguien aún no lo tiene, su nombre lo indica
  («cargando escenario…») y la partida no empieza hasta que lo tienen todos.
- Necesita la recarga en caliente (BepInEx).

## Partidas y reglas

- **Watson descubre comida** cada turno, como en el original. La habilidad dependía del servidor oficial;
  Revival la ha vuelto a activar.
- **Irene ve toda la comida** desde el principio.
- **Arreglos:** la niebla y la navegación de los personajes en escenarios personalizados, y un fallo del
  propio juego que a veces dejaba al asesino andando sin fin y colgaba el turno.
- **Logros de Steam:** se siguen consiguiendo.
- **El evento «Project Winter»** queda abierto, con su avatar desbloqueado. El contenido de pago sigue
  dependiendo de tenerlo en Steam.

Siguiente: **[Preguntas frecuentes](https://github.com/Amras95/crimesight-revival/wiki/Preguntas-frecuentes)**.
