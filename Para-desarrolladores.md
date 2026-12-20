# Para desarrolladores

[← Inicio](https://github.com/AshenAF92/crimesight-revival/wiki/Home-ES) · [English](https://github.com/AshenAF92/crimesight-revival/wiki/For-developers)

- El código, los comentarios, los registros y los mensajes de consola están en inglés (los textos para
  los jugadores se traducen en `launcher/i18n.py` y en el plugin).
- `4_launcher.bat`: abre el lanzador con Python, sin compilar.
- `build_exe.bat`: crea `dist\CrimeSightRevival.exe` (versión de desarrollo, no se actualiza sola).
- `CHANGELOG.md`: novedades de cada versión. Su primer bloque es lo que el lanzador enseña al ofrecer una
  actualización, si el archivo cambia en la subida; si no, enseña el mensaje del commit.
- `plugin/`: código del plugin opcional de BepInEx y su `.dll` ya compilado. Se compila contra los ensamblados
  que genera BepInEx 6 (IL2CPP) en `BepInEx\interop` al arrancar el juego por primera vez; no se incluye
  ningún archivo del juego.
- Cada vez que se sube algo a `main`, GitHub Actions compila el `.exe` en Windows y publica una release
  (`.github/workflows/release.yml`). Los lanzadores instalados la descargan, comprueban su huella
  SHA-256 y se sustituyen solos.
- `tests/`: pruebas automáticas (puntos, fusión de perfiles, partidas completas, los textos del lanzador en todos los idiomas).
  Cada pull request las pasa y comprueba que todo el código Python compila
  (`.github/workflows/checks.yml`). Para pasarlas tú: `python -m unittest discover -s tests -v`.
- Scripts sin lanzador: `1_setup.bat` (dependencias, claves y redirección), `2_server.bat` y
  `3_restore_original_game.bat`.

## Cómo funciona por dentro

Unity 2020.3 con IL2CPP. La dirección del servidor (`https://cott-game.cs.konami.net`) se cambia en
`global-metadata.dat`. El tráfico va cifrado con AES-256-CBC; las claves están en `resources.assets` del
propio juego. La API es `POST /cott/api/index.php` y las partidas van por WebSocket con WAMP v2: el
servidor marca las fases del turno, reparte objetos y decide peligros y asesinatos; la simulación visual
va en el cliente. Extras del servidor comunitario: `POST /revival/sync` (perfiles), `GET /revival/info`,
`GET /revival/mods` (paquete de mods de la sala) y `GET/POST /revival/discord` (vincular Discord para los
avisos de las partidas asíncronas). El servidor público del proyecto guarda además el catálogo de escenarios
(`--catalog`, `server/catalog.py`): `/revival/catalog` para explorar, obtener, publicar y quitar escenarios;
cada lanzador guarda sus claves de publicación en `catalog.json`, en su carpeta de ajustes.

**Mods (`server/modpack.py`, `server/modimage.py`, `launcher/modinject.py`):**

- Los stickers son `StampData` en `resources.assets`; los gratuitos están en el `StampSet` 0. El juego los
  identifica por `tipo | cara` y en red manda la **posición** en la lista (`setIndex`, `dataIndex`), así que
  todos los jugadores de la sala necesitan la misma lista en el mismo orden. Cada sticker nuevo recibe un tipo
  de 1000 a 4095 (el juego usa 0-38) calculado a partir de la carpeta del mod y el nombre del archivo, de modo
  que es estable y el orden (el juego ordena por tipo) sale igual en todos los PCs.
- Los avatares son `CursorAvatarData` en `sharedassets3.assets`, listados por los `CursorAvatarSet` de las
  escenas `level3` (menú) y `level4` (partida); en red viajan por su nombre (`Icon_CSR_<hash>`).
- **Sin BepInEx**, `modinject.py` reconstruye esos archivos con UnityPy partiendo siempre de los originales
  (`*.original`): clona un `StampData`/`CursorAvatarData` de plantilla, añade textura RGBA32 incrustada y
  sprite de 4 vértices, y los añade al final de las listas. Los mensajes se añaden al texto del juego
  (`ctg_name`, en los 11 idiomas). Si la rueda o el avatar guardados (PlayerPrefs) apuntan a un mod que ya no
  está, se cambian por uno del juego.
- **Con BepInEx**, los archivos del juego se quedan originales: el lanzador escribe el conjunto de la sala en
  `BepInEx\csr_live\live.json` (en la carpeta del juego) y el plugin (`plugin/CrimeSightRevivalMods.cs`) crea los
  objetos en memoria (`Texture2D` + `Sprite.Create` + `ScriptableObject.CreateInstance`), los mete en las
  listas del juego y añade los textos a `TextManager.LangText`. Comprueba cada segundo y lo reaplica tras cada
  cambio de escena.
- Por la red viaja un zip interno con las imágenes ya ajustadas y validadas (tamaño, nombres, formato): el
  jugador nunca comprime nada.

