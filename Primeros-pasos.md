# Primeros pasos

[← Inicio](https://github.com/AshenAF92/crimesight-revival/wiki/Home-ES) · [English](https://github.com/AshenAF92/crimesight-revival/wiki/Getting-started)

## Qué necesitas

- **CRIMESIGHT en tu biblioteca de Steam**, instalado, y **Steam abierto** con tu cuenta. Revival no incluye
  ningún archivo del juego: todo se lee de tu propia copia.
- **Windows 10/11 (64 bits)**, o Linux / Steam Deck (más abajo). En Mac no hay versión del juego.

## Instalar

1. Descarga **`CrimeSightRevival.exe`** desde
   [la última versión](https://github.com/AshenAF92/crimesight-revival/releases/latest).
2. Ábrelo. La primera vez tarda unos segundos en preparar las claves y las ilustraciones a partir de tu
   copia del juego. Si Windows avisa ("Windows protegió su PC"), pulsa *Más información* → *Ejecutar de todas
   formas*: pasa con cualquier programa nuevo sin firma de pago.
3. Elige cómo jugar y pulsa el botón. El juego se abre solo, y la sesión termina al cerrarlo.

| Opción | Para qué |
|---|---|
| **Jugar solo** | Partidas contra la IA en tu PC. |
| **Ser anfitrión** | Tus amigos se conectan a tu PC. El lanzador intenta abrir el puerto del router y te da la dirección para pasársela. |
| **Unirme a un amigo** | Escribes la dirección que te pase tu amigo anfitrión. |
| **Servidor propio** | Entras en un servidor de la comunidad, con su contraseña si la tiene. Antes de conectarte, el panel muestra cuánta gente hay conectada, las salas abiertas y las partidas en juego. |

El lanzador sale en el idioma de tu juego (los 11 idiomas del juego). **Juego → Dejar el juego original** deshace
todo lo que cambia Revival.

## Actualizaciones

Cuando sale una versión nueva, el lanzador te avisa al abrirlo, te enseña las novedades y eliges
**Actualizar ahora** o **Ahora no** (queda un aviso junto al número de versión). Para jugar con otras
personas, todos necesitáis la misma versión: solo puedes entrar en un servidor con la misma versión que tu
lanzador, y el lanzador te avisa si no coinciden.

## BepInEx (recarga en caliente)

Casi todo lo que Revival añade dentro del juego funciona con [BepInEx](https://github.com/BepInEx/BepInEx),
un cargador de mods para juegos de Unity: las repeticiones, volver a una partida, las partidas asíncronas,
el mando, los modelos 3D, los personajes nuevos, los escenarios propios, el cursor propio y los botones de
Guía Revival, Créditos Revival y Selección de personajes. También hace que los cambios de mods aparezcan con
el juego abierto (**recarga en caliente**).

- Viene **activado por defecto**. El lanzador lo descarga de su GitHub (34 MB, no viene incluido) y lo
  instala en la carpeta del juego junto al plugin de Revival. El primer arranque tarda un minuto mientras se
  prepara.
- Si la descarga falla, puedes jugar igualmente sin él, y el lanzador lo vuelve a intentar la próxima vez.
- **Mods → Ajustes → Quitar BepInEx** (o **Juego → Dejar el juego original**) lo quita. El lanzador no lo vuelve a
  instalar hasta que pulses **Activar**.

## Si tu amigo no puede entrar

Cuando eres anfitrión, tu router tiene que dejar pasar el puerto **18080 (TCP)**. El lanzador intenta
abrirlo solo (UPnP). Si tu router no lo permite:

- Ábrelo a mano en la configuración del router (reenviar el puerto 18080 TCP a la IP de tu PC), **o**
- Usad una red privada gratuita como **Radmin VPN** (la más sencilla), **Tailscale** o **ZeroTier**, y pásale
  a tu amigo la IP que te dé esa red (por ejemplo `100.64.1.2:18080`).

## Linux / Steam Deck (en pruebas)

El juego funciona con **Proton**, y hay versión del lanzador para Linux:
**`CrimeSightRevival-linux`** en [la última versión](https://github.com/AshenAF92/crimesight-revival/releases/latest).

1. Descárgalo, dale permiso de ejecución (clic derecho → Propiedades → «Es ejecutable», o
   `chmod +x CrimeSightRevival-linux`) y ábrelo. En Steam Deck, desde el **modo escritorio**.
2. El lanzador se abre en tu **navegador** (es el mismo que en Windows). Sigue funcionando mientras la
   pestaña esté abierta; si la cierras sin ninguna partida en marcha, se cierra solo.
3. Encuentra Steam y el juego solo (Steam normal, Flatpak o Snap) y abre el juego por Steam con Proton.

Para BepInEx, además hay que poner esto en las **opciones de lanzamiento** de CRIMESIGHT en Steam
(Propiedades → General). El lanzador te avisa si falta:

```
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

Linux todavía está en pruebas. Si algo no funciona, por favor
cuéntanoslo en nuestro [canal de fallos de Discord](https://discord.gg/RAdXm7RQA3).

Siguiente: **[Cómo se juega](https://github.com/AshenAF92/crimesight-revival/wiki/C%C3%B3mo-se-juega)**.
