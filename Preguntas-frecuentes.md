# Preguntas frecuentes

[← Inicio](https://github.com/Amras95/crimesight-revival/wiki/Home) · [English](https://github.com/Amras95/crimesight-revival/wiki/FAQ)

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
[README](https://github.com/Amras95/crimesight-revival#si-tu-amigo-no-puede-entrar).

### ¿Pierdo mi progreso si reinstalo el juego?

No. Se guarda en `%APPDATA%\CrimeSightRevival`, fuera de la carpeta del juego. Con **Tu progreso** en el
lanzador puedes exportarlo o hacer copia automática en la nube.

### Elegí un escenario personalizado y se jugó otro

Pasa si alguien de la sala no lo tenía al empezar, normalmente porque no tiene la recarga en caliente
(BepInEx). En la sala, junto a su nombre pone «sin el escenario». Activadla todos en **Mods** o elegid otro
escenario.

### No veo mis escenarios en la lista del juego

- Comprueba que están **activados** en el creador (máximo 20 a la vez) y que no tienen problemas marcados
  en rojo.
- Necesitas la **recarga en caliente** (BepInEx) activada en **Mods**.
- Si estás en la sala de otra persona, ves los escenarios de esa sala; los tuyos vuelven al salir.

### Mi avatar se ve recortado o como una burbuja

Los avatares importados con versiones antiguas del lanzador se recortaban en círculo. Quítalo y vuelve a
añadirlo: ahora la imagen toma la forma del marco que elijas.

### ¿Puedo jugar con mando?

Sí, con la recarga en caliente (BepInEx) activada. Los botones y lo que necesitas según tu mando están en
[Controles](https://github.com/Amras95/crimesight-revival/wiki/Mando).

### ¿Puedo jugar en Linux o Steam Deck?

Sí, en pruebas. Descarga `CrimeSightRevival-linux` y sigue los pasos del
[README](https://github.com/Amras95/crimesight-revival#linux--steam-deck-en-pruebas).

### ¿Puedo montar un servidor para mi comunidad?

Sí, en cualquier ordenador o VPS con Python. Mira
[Montar un servidor](https://github.com/Amras95/crimesight-revival#montar-un-servidor-por-ejemplo-en-un-vps)
en el README.

### He encontrado un fallo

Abre una [incidencia en GitHub](https://github.com/Amras95/crimesight-revival/issues) contando qué pasó, en
qué escenario y con qué papel. Si puedes, adjunta el registro del servidor
(`%APPDATA%\CrimeSightRevival\data\server.log`).
