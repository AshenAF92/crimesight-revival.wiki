# Preguntas frecuentes

[← Inicio](https://github.com/AshenAF92/crimesight-revival/wiki/Home-ES) · [English](https://github.com/AshenAF92/crimesight-revival/wiki/FAQ)

### ¿Necesito comprar algo?

Solo tener **CRIMESIGHT en tu biblioteca de Steam**. Revival es gratuito y no incluye archivos del juego:
usa tu propia copia. Steam tiene que estar abierto con tu cuenta.

### Windows dice «Windows protegió su PC» al abrir el lanzador

Pulsa **Más información → Ejecutar de todas formas**. Pasa con cualquier programa nuevo que no lleve una
firma de pago.

### Algo de Revival no aparece en el juego

Las repeticiones, el mando, los modelos 3D, los escenarios propios, la Guía Revival y casi todos los extras
dentro del juego necesitan **BepInEx**. Comprueba que está activado en **Mods → Ajustes**. Más en
[Primeros pasos](https://github.com/AshenAF92/crimesight-revival/wiki/Primeros-pasos#bepinex-recarga-en-caliente).

### Mi amigo no puede entrar en mi partida

Como anfitrión, tu router debe dejar pasar el puerto **18080 (TCP)**. El lanzador lo intenta solo; si no lo
consigue, ábrelo a mano en el router o usad una red privada gratuita como **Radmin VPN**, **Tailscale** o
**ZeroTier**. Los detalles están en
[Primeros pasos](https://github.com/AshenAF92/crimesight-revival/wiki/Primeros-pasos#si-tu-amigo-no-puede-entrar).

### ¿Pierdo mi progreso si reinstalo el juego?

No. Se guarda en `%APPDATA%\CrimeSightRevival`, fuera de la carpeta del juego. Con **Tu progreso** en el
lanzador puedes exportarlo o hacer copia automática en la nube. Mira
[Progreso y puntos](https://github.com/AshenAF92/crimesight-revival/wiki/Progreso-y-puntos).

### ¿Siguen funcionando los logros y el evento Project Winter?

Sí. Los logros de Steam se siguen consiguiendo, y el evento Project Winter queda abierto con su avatar
desbloqueado. El contenido de pago sigue dependiendo de tenerlo en Steam.

### ¿Cómo salgo de una partida sin cerrar el juego?

En la fase de mando, abre los **Ajustes del sistema** (la llave inglesa, arriba a la derecha) y pulsa
**Penalización**. Cuenta como derrota. Si en tu equipo hay otra persona, se le pregunta primero. Mira
[Rendirse y volver](https://github.com/AshenAF92/crimesight-revival/wiki/Rendirse-y-volver).

### El juego se me cerró o se colgó en mitad de una partida

Tu sitio se guarda 15 minutos. Abre el juego de nuevo (como anfitrión o en solitario, pulsa **Reabrir el
juego** en el lanzador; en la sala de un amigo, vuelve a unirte a su sesión) y pulsa **Jugar**: una ventana
te pregunta si quieres volver. Mira
[Rendirse y volver](https://github.com/AshenAF92/crimesight-revival/wiki/Rendirse-y-volver#volver-tras-un-cierre).

En una partida asíncrona no hay ese límite de tiempo: vuelve a ella desde **Selección de sala**.

### ¿Cómo juego una partida durante varios días?

En un servidor de la comunidad, marca **Partida asíncrona** al crear la sala. Mira
[Partidas asíncronas](https://github.com/AshenAF92/crimesight-revival/wiki/Partidas-as%C3%ADncronas).

### No me llegan los avisos de Discord

- El servidor tiene que tenerlos: si los tiene, **Vincular Discord** sale en el panel de Servidor propio del
  lanzador cuando has escrito su dirección. Púlsalo y entra con Discord.
- Solo avisa en las partidas asíncronas, cuando una partida lleva unos minutos esperándote y no estás en
  ella, y con el resultado cuando acaba.
- Comprueba que ves el canal de Discord del servidor y que no tienes sus notificaciones silenciadas.

### Siendo Irene, ¿cómo le digo a Moriarty IA qué hacer?

Con el sticker «¡Aquí tienes a tu asesino!» sobre un personaje y luego el indicador «Moverse» en el suelo.
Paso a paso en
[IA y juego en solitario](https://github.com/AshenAF92/crimesight-revival/wiki/IA-y-juego-en-solitario#irene-decirle-a-moriarty-qué-hacer).

### ¿Puedo jugar con mando?

Sí. Los botones y lo que necesitas según tu mando están en
[Jugar con mando](https://github.com/AshenAF92/crimesight-revival/wiki/Mando).

### ¿Puedo jugar en Linux o Steam Deck?

Sí, aunque todavía está en pruebas. Descarga `CrimeSightRevival-linux` y sigue los pasos de
[Primeros pasos](https://github.com/AshenAF92/crimesight-revival/wiki/Primeros-pasos#linux--steam-deck-en-pruebas).

### ¿Puedo montar un servidor para mi comunidad?

Sí, en cualquier ordenador o VPS con Python. Mira
[Montar un servidor](https://github.com/AshenAF92/crimesight-revival/wiki/Montar-un-servidor).

### Mi modelo 3D o mi personaje nuevo no aparece

- Comprueba que BepInEx está activado en **Mods → Ajustes**.
- Si el juego está abierto, pulsa **Recargar** en la ventana de Mods después de añadir un modelo o de
  volver a exportarlo.
- Si el modelo se ve mal, `BepInEx\LogOutput.log` (en la carpeta del juego) tiene líneas que empiezan por
  `[Models]` que dicen qué huesos se han reconocido.

### ¿Cómo elijo qué personajes pueden salir?

Si eres el anfitrión (en otros servidores, si creaste la sala), pulsa **Selección de personajes** en la sala de espera del juego y marca quién puede
salir (mínimo 6). En cada partida salen 6 de los marcados, al azar.

### No veo mis escenarios en la lista del juego

- Comprueba que están **activados** en el creador (máximo 20 a la vez) y que no tienen problemas marcados
  en rojo.
- Comprueba que BepInEx está activado en **Mods → Ajustes**.
- En una sala, la lista tiene los escenarios de todos los que están en ella, los tuyos incluidos. En un
  servidor dedicado iniciado sin `--accept-player-mods`, solo salen los del propio servidor.

### He encontrado un fallo

Pulsa **Informar de un fallo** abajo en el lanzador. Guarda un zip en tu Escritorio con los registros y tu última
repetición, y abre nuestro [canal de fallos de Discord](https://discord.gg/RAdXm7RQA3). Cuenta allí qué pasó, en
qué escenario y con qué papel, y adjunta el zip.
