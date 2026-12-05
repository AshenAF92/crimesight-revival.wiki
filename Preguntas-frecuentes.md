# Preguntas frecuentes

[← Inicio](https://github.com/Amras95/crimesight-revival/wiki/Home-ES) · [English](https://github.com/Amras95/crimesight-revival/wiki/FAQ)

### ¿Necesito comprar algo?

Solo tener **CRIMESIGHT en tu biblioteca de Steam**. Revival es gratuito y no incluye archivos del juego:
usa tu propia copia. Steam tiene que estar abierto con tu cuenta.

### Windows dice «Windows protegió su PC» al abrir el lanzador

Pulsa **Más información → Ejecutar de todas formas**. Pasa con cualquier programa nuevo que no lleve una
firma de pago.

### Mi amigo no puede entrar en mi partida

Como anfitrión, tu router debe dejar pasar el puerto **18080 (TCP)**. El lanzador lo intenta solo; si no
lo consigue, ábrelo a mano en el router o usad una red privada gratuita como **Radmin VPN**, **Tailscale** o
**ZeroTier**. Los detalles están en el
[README](https://github.com/Amras95/crimesight-revival/blob/main/README.es.md#si-tu-amigo-no-puede-entrar).

### ¿Pierdo mi progreso si reinstalo el juego?

No. Se guarda en `%APPDATA%\CrimeSightRevival`, fuera de la carpeta del juego. Con **Tu progreso** en el
lanzador puedes exportarlo o hacer copia automática en la nube. Para empezar de cero a propósito, usa
**Reiniciar perfil…** en esa misma ventana.

### Elegí un escenario personalizado y se jugó otro

Pasa si alguien de la sala no lo tenía al empezar, normalmente porque no tiene la recarga en caliente
(BepInEx). En la sala, junto a su nombre pone «sin el escenario». Activadla todos en **Mods** o elegid otro
escenario.

### No veo mis escenarios en la lista del juego

- Comprueba que están **activados** en el creador (máximo 20 a la vez) y que no tienen problemas marcados
  en rojo.
- Necesitas la **recarga en caliente** (BepInEx) activada en **Mods**.
- Si estás en la sala de otra persona, ves los escenarios de esa sala; los tuyos vuelven al salir.

### Mi avatar se ve recortado, como una burbuja o con huecos

Actualiza el lanzador: ahora el avatar llena el marco que elijas, sin huecos, y se prepara de nuevo al
empezar cada sesión, así que no hace falta volver a añadirlo.

### ¿Cómo salgo de una partida sin cerrar el juego?

En la fase de mando, abre los **«Ajustes del sistema»** (la llave inglesa, arriba a la derecha) y pulsa
**«Penalización»**. Puedes hacerlo con cualquier papel desde el primer turno; cuenta como derrota. Si en tu
equipo hay otra persona, se le pregunta primero y tiene 20 segundos para aceptar; si dice que no o no
contesta, la partida sigue.

Si simplemente te vas mientras otras personas siguen jugando, te llevas la derrota y una IA lleva tu papel
hasta el final.

### El juego se me cerró o se colgó en mitad de una partida

Tu sitio se guarda 15 minutos y, si hay más personas jugando, una IA cubre tu papel mientras tanto. Abre el
juego de nuevo (como anfitrión o en solitario, pulsa **Reabrir el juego** en el lanzador; en la sala de un
amigo, vuelve a unirte a su sesión) y pulsa **Jugar**: una ventana te pregunta si quieres volver. Más
detalles en **[Novedades de Revival](https://github.com/Amras95/crimesight-revival/wiki/Novedades-de-Revival#salir-de-una-partida-y-entrenamiento)**.

En una partida asíncrona no hay límite de 15 minutos y ninguna IA ocupa tu papel: la partida te espera.
Vuelve a ella desde **Selección de sala**.

### ¿Cómo juego una partida durante varios días?

En un servidor de la comunidad, marca **Partida asíncrona** al crear la sala. Cada uno manda sus órdenes
cuando tiene tiempo; para dejarla hasta luego, usa **Salir por ahora** en los **Ajustes del sistema** (no
cuenta como derrota), y vuelve desde **Selección de sala**. En cada turno, un bando tiene 3 días para jugar.
Más detalles en
**[Novedades de Revival](https://github.com/Amras95/crimesight-revival/wiki/Novedades-de-Revival#partidas-asíncronas)**.

### No me llegan los avisos de Discord

- El servidor tiene que tenerlos: si los tiene, **Vincular Discord** sale en el panel de Servidor propio del
  lanzador cuando has escrito su dirección. Púlsalo y entra con Discord.
- Solo avisa en las partidas asíncronas, cuando una partida lleva unos minutos esperándote y no estás en
  ella, y con el resultado cuando acaba.
- Comprueba que ves el canal de Discord del servidor y que no tienes sus notificaciones silenciadas.

### Siendo Irene, ¿cómo le digo a Moriarty IA qué hacer?

Con el sticker «¡Aquí tienes a tu asesino!» sobre un personaje y luego el indicador «Moverse» en el suelo.
Paso a paso en **[Novedades de Revival](https://github.com/Amras95/crimesight-revival/wiki/Novedades-de-Revival#ayudas-en-solitario-para-irene-y-watson)**.

### ¿Puedo jugar con mando?

Sí, con la recarga en caliente (BepInEx) activada. Los botones y lo que necesitas según tu mando están en
[Controles](https://github.com/Amras95/crimesight-revival/wiki/Mando).

### ¿Puedo jugar en Linux o Steam Deck?

Sí, en pruebas. Descarga `CrimeSightRevival-linux` y sigue los pasos del
[README](https://github.com/Amras95/crimesight-revival/blob/main/README.es.md#linux--steam-deck-en-pruebas).

### ¿Puedo montar un servidor para mi comunidad?

Sí, en cualquier ordenador o VPS con Python. Mira
[Montar un servidor](https://github.com/Amras95/crimesight-revival/blob/main/README.es.md#montar-un-servidor-por-ejemplo-en-un-vps)
en el README.

### Mi modelo 3D o mi personaje nuevo no aparece

- Comprueba que la **recarga en caliente** (BepInEx) está activada en **Mods → Ajustes**.
- Si el juego está abierto, pulsa **Recargar** en la ventana de Mods después de añadir un modelo o de
  volver a exportarlo.
- Si el modelo se ve mal, `BepInEx\LogOutput.log` (en la carpeta del juego) tiene líneas que empiezan por
  `[Models]` que dicen qué huesos se han reconocido.

### ¿Cómo elijo qué personajes pueden salir?

Si eres el anfitrión, pulsa **Selección de personajes** en la sala de espera del juego y marca quién puede
salir (mínimo 6). En cada partida salen 6 de los marcados, al azar.

### He encontrado un fallo

Abre una [incidencia en GitHub](https://github.com/Amras95/crimesight-revival/issues) contando qué pasó, en
qué escenario y con qué papel. Si puedes, adjunta el registro del servidor
(`%APPDATA%\CrimeSightRevival\data\server.log`).
