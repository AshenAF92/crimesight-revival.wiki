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
  ningún archivo del juego. Si lo cambias, vuelve a compilarlo y sube también el `.dll`: una prueba comprueba que
  coinciden.
- Cada vez que se sube algo a `main`, GitHub Actions compila el `.exe` en Windows y publica una release
  (`.github/workflows/release.yml`). Los lanzadores instalados la descargan, comprueban su huella
  SHA-256 y se sustituyen solos.
- `tests/`: pruebas automáticas (puntos, fusión de perfiles, partidas completas, los textos del lanzador en todos los idiomas).
  Cada pull request las pasa y comprueba que todo el código Python compila
  (`.github/workflows/checks.yml`). Para pasarlas tú: `python -m unittest discover -s tests -v`.
- Scripts sin lanzador: `1_setup.bat` (dependencias, claves y redirección), `2_server.bat` y
  `3_restore_original_game.bat`.

## Modo desarrollador

Solo en el lanzador abierto desde el código (`4_launcher.bat`); las versiones publicadas no lo tienen. Activa **Developer
mode** en la ventana de mods, al final de **Ajustes**. Ahí aparece una pestaña **Developer** con dos secciones, que solo
cuentan en las partidas que alojas o juegas en solitario:

- **Villain and target**: elige quiénes son el villano y el objetivo.
- **AI player**: deja que Claude, otra IA o un script juegue en un asiento de IA.

### Jugador IA

La IA tiene que poder leer y escribir archivos en el PC que aloja. Dale esta sección y dile que juegue.

1. Actívalo, ponle un nombre y pulsa **Jugar solo** o **Ser anfitrión**. El juego puede quedarse en
   los menús.
2. Alguien crea una sala con un asiento de IA y un límite de tiempo largo. Las salas asíncronas no valen.
3. La IA entra en la sala y su nombre aparece allí con «(IA)». Luego la partida empieza como siempre.

Todo pasa por dos archivos en `%APPDATA%\CrimeSightRevival\data\ai_player`. El servidor los mira una vez por segundo.

En un servidor dedicado con página de administración, actívalo ahí, en **AI player** (tras un reinicio vuelve a estar
apagado). Los archivos están en la carpeta `ai_player` de la carpeta de datos del servidor.

**`board.json`** (lo lee la IA) se reescribe cada vez que algo cambia. `phase` dice qué está pasando:

| `phase` | Qué hacer |
|---|---|
| `no room` | `rooms` tiene las salas en las que puede entrar |
| `waiting for the match` | esperar |
| `orders` | dar las órdenes del turno antes de `answer_before` |
| `wait` | el turno se está jugando |
| `deduction` | acusar a alguien (60 segundos) |
| `ended` | `villain`, `target` y `winner` |

`people` tiene los jugadores que hay en la sala, así la IA sabe cuándo se va alguien. Tras una revancha, `phase` pasa
de `ended` a `waiting for the match`.

Solo tiene lo que sabe el rol de ese asiento. `characters` tiene los seis personajes (del 0 al 5) y, en `options`, todas
las órdenes que la IA puede dar a cada uno en ese turno. `history` tiene lo que hizo cada uno en los turnos anteriores.
`reply` dice si se aceptó el último `orders.json` y, si no, por qué.

**`orders.json`** (lo escribe la IA) lleva un mensaje cada vez:

```json
{"room": "000001"}
{"turn": 3, "orders": [{"character": 2, "option": "search:31:3"}], "final": false}
{"turn": 3, "orders": [{"character": 2, "option": "move:14"}], "accuse": 4, "final": true}
{"turn": 10, "accuse": 4}
{"leave": true}
```

- Hasta `orders_allowed` órdenes, cada una para un personaje distinto, con una opción copiada de `options`.
- Puede mandar órdenes las veces que quiera: cuentan las últimas válidas. **Mejor mandar pronto unas buenas y luego
  mejorarlas.** El turno espera hasta que `final` sea true o se acabe el tiempo, y entonces se juegan las últimas. Si no
  mandó ninguna, las da la IA normal. Una lista vacía significa no dar órdenes.
- El bando de Sherlock puede mandar `accuse` en cualquier turno: es su sospechoso si no contesta a tiempo en la
  deducción final. En la fase `deduction`, la acusación no se puede cambiar.

| Opción | Qué hace |
|---|---|
| `move:SQUARE` | ir allí. `run` es true si tiene que correr, lo que parece sospechoso. `distance` tiene los pasos desde esa casilla hasta cada personaje, del 0 al 5, donde está ahora |
| `search:SQUARE:FURNITURE` | registrar ese mueble |
| `pick:SQUARE:ITEM` | recoger ese objeto del suelo |
| `heal:SQUARE:CHARACTER`, `feed:SQUARE:CHARACTER` | usar una medicina en alguien de esa casilla, o darle comida. Solo funciona si se queda allí |
| `spray:SQUARE:SPRAYED` | ir a una casilla y rociar la de al lado |
| `attack:SQUARE:ID` | atacar a un perro salvaje o al traidor |
| `fix_gas:SQUARE:LEAK` | arreglar una fuga de gas |
| `break_fusebox:SQUARE:FURNITURE` | Moriarty: romper una caja de fusibles que no esté protegida (a oscuras desde el turno siguiente) |
| `fix_light:SQUARE:FURNITURE` | bando de Sherlock, a oscuras: devolver la luz |
| `open_passage:SQUARE:PASSAGE` | abrir un pasadizo secreto que alguien haya encontrado |
| `assail` | Moriarty: el villano va a por el objetivo |

El número de una casilla es `x * 10 + z`, y `rooms` dice qué casillas tiene cada sala. Las reglas son las de siempre: si
los dos bandos dan órdenes al mismo personaje, gana Moriarty, y los personajes sin órdenes actúan por su cuenta.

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

