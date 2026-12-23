# Montar un servidor

[← Inicio](https://github.com/AshenAF92/crimesight-revival/wiki/Home-ES) · [English](https://github.com/AshenAF92/crimesight-revival/wiki/Running-a-server)

Para un grupo o una comunidad que quiere su propio servidor siempre encendido, por ejemplo en un VPS.
Para jugar con amigos de vez en cuando, basta con **Ser anfitrión** en el lanzador.

## Cómo montarlo

1. En tu PC, con el juego instalado: `python tools/extract_keys.py "<carpeta del juego>"`. Crea
   `server/keys.json` con las claves de **tu** copia. Súbelo al servidor junto con la carpeta `server/`.
2. En el servidor (Python 3.10+): `pip install aiohttp pycryptodome` y
   `python server.py --password UNA_CONTRASEÑA` (puerto 18080; ábrelo en el cortafuegos).
3. Los jugadores usan «Servidor propio» con `IP_O_DOMINIO:18080` y la contraseña.
4. Opcional: `--mods-dir CARPETA` ofrece a los jugadores los mods de esa carpeta (misma estructura que la
   carpeta de mods del lanzador; necesita `pip install pillow`).
5. Opcional: `--stages-dir CARPETA` añade a todas las salas los escenarios del creador que haya en esa
   carpeta (los `.json` de `%APPDATA%\CrimeSightRevival\mods\stages`). Con `--accept-player-mods`, los
   mods, modelos 3D y escenarios que traen los jugadores llegan a las salas en las que entran, como en un
   servidor que alguien hospeda; sin él, solo se usan los del propio servidor.
6. Las partidas asíncronas vienen activadas; `--no-async` las desactiva. Se guardan en memoria: reiniciar el
   servidor las termina.
7. Opcional, avisos por Discord de las partidas asíncronas: `--discord ARCHIVO`, un JSON que se queda en el
   servidor (no lo compartas nunca): `{"webhook": "...", "client_id": "...", "client_secret": "..."}`. El
   webhook es el de tu canal (Ajustes del canal → Integraciones → Webhooks). El ID y el secreto de cliente
   salen de una aplicación del [Discord Developer Portal](https://discord.com/developers/applications)
   (OAuth2), con `http://localhost:18089/discord` añadido como redirección. Los jugadores solo comparten con
   tu servidor el ID y el nombre de su cuenta de Discord.

8. Opcional, una página de administración: `--admin-password OTRA_CONTRASEÑA` (o la variable de entorno
   `CSR_ADMIN_PASSWORD`) y abre `http://IP_O_DOMINIO:18080/revival/admin`. Muestra las salas y partidas (a
   quién espera una partida asíncrona y su plazo), los jugadores conectados, los stickers, avatares, modelos
   3D y escenarios que comparten los jugadores, las últimas partidas y el registro del servidor. Desde ella
   puedes cerrar una sala atascada, desconectar a un jugador, quitar algo que ha compartido un jugador (queda
   rechazado para ese jugador), enviar un aviso, dejar que
   [una IA externa](Para-desarrolladores#jugador-ia) juegue en un asiento de IA y reiniciar el
   servidor. Reiniciar solo lo vuelve a poner en marcha si algo lo arranca de nuevo, como un servicio de systemd con `Restart=always`. Sin la opción, la
   página no existe. La página no va cifrada (HTTP normal), así que usa una contraseña que no uses en ningún
   otro sitio.

La contraseña protege la sincronización de perfiles: el juego solo se identifica con su ID de Steam,
así que un servidor sin contraseña permitiría a cualquiera hacerse pasar por otro jugador.

