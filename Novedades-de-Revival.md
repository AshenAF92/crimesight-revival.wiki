# Novedades de Revival

[← Inicio](https://github.com/AshenAF92/crimesight-revival/wiki/Home-ES) · [English](https://github.com/AshenAF92/crimesight-revival/wiki/Revival-features)

Todo lo que CRIMESIGHT Revival añade o cambia respecto al juego original. La lista de cambios de cada
versión está en el [CHANGELOG](https://github.com/AshenAF92/crimesight-revival/blob/main/CHANGELOG.md), y el
lanzador te la enseña antes de actualizar.

## El lanzador

- **Cuatro formas de jugar:** solo contra la IA, ser anfitrión para tus amigos, unirte a un amigo o entrar
  en un servidor propio con contraseña.
- **Se actualiza cuando tú quieras:** al abrirlo te enseña las novedades de la versión nueva y eliges
  «Actualizar ahora» o «Ahora no».
- **Tu progreso es tuyo:** partidas, victorias y puntos se guardan en tu PC. Puedes exportarlos a un archivo
  `.csrsave` o hacer copia automática en OneDrive, Google Drive o Dropbox.
- **Empieza de cero:** **Reiniciar perfil…** en «Tu progreso» borra todas tus partidas, victorias,
  puntos y el progreso del tutorial. Los servidores y los PC de tus amigos descartan tu perfil antiguo la
  próxima vez que se sincronizan contigo, así que no vuelve nunca. No se puede deshacer.
- **En tu idioma:** los 11 idiomas del juego.
- **Windows y Linux / Steam Deck** (este último, en pruebas).

## Jugar con mando

Los mandos de Xbox, PlayStation, Switch y Steam Deck funcionan en las partidas, los menús y las ventanas
propias de Revival. Cómo configurarlo y todos los botones: [Jugar con mando](https://github.com/AshenAF92/crimesight-revival/wiki/Mando).
Necesita la recarga en caliente (BepInEx).

## IA para todos los papeles

- Sherlock, Moriarty, Irene y Watson pueden ser IA, con cinco dificultades: Fácil, Normal, Difícil, Experto
  y Pesadilla. En la sala, expulsar a una IA abre una ventana en la que eliges su dificultad (con una frase
  que explica cada una), la aplicas a todas las IA a la vez o dejas el hueco libre.
- Las IA de tu bando **te avisan con un indicador** de qué personajes van a mover cada turno, así sabes qué
  hace tu compañero.
- Si les dices que un personaje lo llevas tú («Yo controlaré a…»), lo dejan en paz y te contestan
  **«Entendido»**. Además, una orden tuya nunca la pisa la IA de tu propio bando.
- **A menudo contestan a tus stickers** con uno que pega («Hola» → «Hola»), para que no parezca que juegas
  solo. Siempre contestan con un sticker gratuito, también a los de pago. Con los tuyos propios, se guían
  por lo que hayas elegido en **Equivale a…** en el lanzador, y no contestan si está vacío.
- **Watson IA señala cada sitio nuevo con comida** que descubre, justo encima y con las propias frases de
  Watson.

## Ayudas en solitario para Irene y Watson

Irene y Watson solo mueven a un personaje, así que en solitario dependes mucho de tu compañero IA. Cuando
eres la única persona de la sala:

- **Tu compañero IA juega en Difícil** (o en Experto si los rivales están en Experto o Pesadilla), aunque
  la sala esté en Normal; su nivel sale junto a su nombre en la partida. Los rivales siguen en el nivel que
  elijas, y tus puntos van por su nivel, no por el de tu compañero.
- **Con Irene, das instrucciones a Moriarty:**
  1. Pon el **sticker** de Irene **«¡Aquí tienes a tu asesino!»** sobre un personaje. Moriarty lo moverá
     este turno y te contesta «Entendido». Si el sticker no cae justo encima, cuenta el personaje más
     cercano.
  2. Justo después, pon el indicador de Irene **«Moverse»** en el **suelo**, donde quieras que vaya. Si no
     pones ninguno, Moriarty lo mueve a su manera.
  3. Puedes hacerlo con **dos personajes por turno** (sticker y «Moverse» para cada uno) mientras tú
     controlas el tuyo.
  4. **Para matar:** sticker sobre el **asesino** y «Moverse» en la **casilla del objetivo**. Si lleva arma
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

- **Rendirse:** en la fase de mando, los **«Ajustes del sistema»** (la llave inglesa, arriba a la derecha)
  siempre tienen el botón **«Penalización»**, con cualquier papel, desde el primer turno y en cualquier
  partida. Cuenta como derrota. Si en tu equipo hay otra persona, tiene que aceptar antes (tiene 20
  segundos para contestar); si dice que no o no contesta, la partida sigue.
- **Salir a mitad de partida:** te llevas la derrota y, si quedan otras personas, una IA llamada
  «<tu nombre> (IA)» ocupa tu lugar hasta el final. Si no queda nadie más, cuenta como rendirse.
- **Volver a una partida:** si el juego se cierra, se cuelga o pierde la conexión en mitad de una partida,
  tu sitio se guarda **15 minutos**. Si hay más personas jugando, una IA cubre tu papel mientras tanto; en
  solitario, la partida te espera. Abre el juego de nuevo (como anfitrión o en solitario, el lanzador enseña
  **Reabrir el juego**; en la sala de un amigo, vuelve a unirte a su sesión) y pulsa **Jugar**: una ventana
  te pregunta si quieres volver. La partida se reproduce rápido hasta donde va y recuperas tu papel. Pasados
  15 minutos, la IA se queda con tu papel y cuenta como derrota. Necesita la recarga en caliente (BepInEx).

## Partidas asíncronas

En un servidor de la comunidad, marca **Partida asíncrona** al crear la sala: nadie tiene que jugar de una
sentada. Cada uno manda sus órdenes cuando tiene tiempo, y la partida le espera.

- **Salir por ahora:** en los **Ajustes del sistema**, junto a **Penalización** (**Y** con el mando). No
  cuenta como derrota, y nadie juega por ti mientras no estás: ninguna IA ocupa tu papel.
- **Volver:** tus partidas asíncronas salen en **Selección de sala**, solo para sus jugadores. Enseñan
  **Tu turno** cuando te esperan; al señalar una ves sus jugadores, sus papeles, a quién espera y el tiempo
  que queda. Pulsa una: la partida se reproduce rápido hasta donde va y recuperas tu papel.
- **Tiempo límite:** en cada turno, un bando tiene **3 días** para mandar sus órdenes. Si no, se rinde (si
  nadie juega, la partida acaba sin resultado). Hasta **5** partidas asíncronas a la vez.
- **Rendirse desde la lista:** clic derecho en la partida en Selección de sala (**Y** con el mando), si
  estás solo en tu bando. Con un compañero, os rendís juntos dentro de la partida, como siempre.
- **Novedades:** al volver a la pantalla de inicio, el juego te dice qué partidas te esperan y cómo acabaron
  las que terminaron mientras no estabas.
- **Avisos por Discord:** en los servidores que los tienen, aparece **Vincular Discord** en el panel de
  Servidor propio del lanzador. Entra con Discord (solo se comparten el nombre y el ID de tu cuenta) y el
  servidor te menciona en su canal de Discord cuando una partida te espera, otra vez cuando queda menos de un
  día, y con el resultado cuando acaba.
- Al jugar desde el lanzador (Ser anfitrión, Jugar solo) no hay partidas asíncronas: el servidor tiene que
  estar encendido durante días. Necesita la recarga en caliente (BepInEx).

## Repeticiones

Cada partida que terminas se guarda en tu PC, las 10 últimas, y se vuelve a ver en el visor de repeticiones
del propio juego. El botón **Repetición** de la pantalla de resultados también vuelve a funcionar.

- **Repeticiones**, en el menú Jugar, las muestra con la fecha, el escenario, quién llevó cada papel y tu
  resultado. **Eliminar** borra una, tras preguntar.
- En el visor, las flechas cambian de turno, **Cambiar visualización de indicador** muestra u oculta las
  órdenes de todos y **Abandonar** vuelve. Con mando: la cruceta y X.
- Las repeticiones usan el aspecto original del juego: sin modelos 3D, personajes nuevos ni avatares.
- Necesita la recarga en caliente (BepInEx).

## Discord

- **Rich Presence**: mientras el juego está abierto desde el lanzador, tus amigos de Discord ven qué haces
  (en los menús, en una sala o en una partida, nunca tu papel). Se quita en **Mods → Ajustes → Discord Rich
  Presence**.
- **Invitaciones**: mientras tu sala espera jugadores, elige **Invitar a CRIMESIGHT Revival** en el botón
  **+** de un chat de Discord. Cuando tu amigo acepta, su lanzador entra en tu servidor y el juego le pregunta
  si quiere unirse a tu sala.

## Mods: stickers y avatares

- Añade **tus propios stickers y avatares** desde el lanzador (Mods), a partir de cualquier imagen. Una
  lámina con varios stickers se separa sola y se les quita el fondo.
- Los avatares **llenan el marco** que elijas en el juego, sin huecos.
- Se **comparten con la sala**: quien se une se descarga los del anfitrión, y tú puedes ofrecer los tuyos.
- Nunca tocan los stickers ni avatares originales, tampoco los de pago.
- **Activa o desactiva tus stickers o tus avatares** con su interruptor en **Mods → Stickers y avatares**.
- Con la **recarga en caliente** (BepInEx, activada por defecto) los cambios se ven sin reiniciar el juego.

## Modelos 3D

- Pon a los personajes **tus propios modelos 3D** desde el lanzador (**Mods → Modelos**): archivos `.fbx` o
  `.glb`, o una carpeta con un modelo y sus texturas. Los modelos humanoides (Mixamo, VRChat/Unity, VRoid,
  Blender, DAZ, MMD…) se ajustan solos, y en ellos se ven las animaciones del juego.
- **Tus propias animaciones:** sustituye el reposo, el andar o el correr de cualquier personaje por una
  animación (por ejemplo de Mixamo), en los modelos del juego o en los tuyos.
- **Los materiales transparentes** (cristal, lentes…) mantienen su transparencia, también en los modelos
  `.fbx`.
- Se **comparten con la sala**: en tu sala todos ven tus modelos, y si entras en la sala de otro, los tuyos
  se le ofrecen al anfitrión.
- Necesita la recarga en caliente (BepInEx).

## Personajes nuevos y Selección de personajes

- Un modelo también puede ser un **personaje nuevo** que entra en el sorteo de cada partida en vez de
  sustituir siempre a alguien: en cada partida salen 6 de los personajes activados, y los originales y los
  nuevos tienen la misma probabilidad.
- Ponle un nombre, un retrato, sus propias frases y animaciones. Sin nombre o sin frases, usa los del
  personaje cuyo sitio ocupa; sin retrato, se hace uno a partir de su modelo; sin animaciones, se mueve
  como el personaje elegido en **Animaciones de**. Siempre juega como el personaje cuyo sitio ocupa.
- El botón **Selección de personajes** de la sala de espera enseña a todos los personajes con su retrato y
  su modelo 3D girando. El anfitrión marca quién puede salir (mínimo 6); los demás pueden verlo, pero no
  cambiarlo.
- Los personajes de tipo **Traidor** todavía no salen en las partidas.
- Necesita la recarga en caliente (BepInEx).

## Cursor propio

Convierte cualquier imagen en tu cursor del ratón en **Mods → Ajustes → Cursor**, y elige su punto de
clic. Solo lo ves tú. Necesita la recarga en caliente (BepInEx).

## Dentro del juego

- **Guía Revival:** un botón en el menú Jugar, junto a Tutorial, que explica lo que añade Revival, con los
  botones de tu mando si usas uno. Disponible en los 11 idiomas del juego.
- **Créditos Revival:** un botón en la ventana de Opciones, debajo de Títulos de crédito.
- **Lista de jugadores:** si el anfitrión activa **Revelar compañero (equipo detective)** en los Ajustes del
  juego de la sala (desactivado por defecto, como en el juego original), Sherlock ve el icono de Watson junto a
  su nombre, y Watson ve el de Sherlock.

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
- **Irene conoce un par de sitios con comida** desde el principio, como Sherlock.
- **Acusaciones distintas:** si Sherlock y Watson acusan a personajes distintos, solo gana el que acierta;
  el otro empata.
- **Partida rápida:** con «Sin preferencias», se elige al azar uno de los modos del juego (2, 3 o 4
  jugadores, o 4 con Irene y Watson) y las IA llenan los huecos libres.
- **Logros de Steam:** se siguen consiguiendo.
- **El evento «Project Winter»** queda abierto, con su avatar desbloqueado. El contenido de pago sigue
  dependiendo de tenerlo en Steam.

Siguiente: **[Preguntas frecuentes](https://github.com/AshenAF92/crimesight-revival/wiki/Preguntas-frecuentes)**.
