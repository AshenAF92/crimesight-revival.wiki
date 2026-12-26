# Modelos 3D y personajes nuevos

[← Inicio](https://github.com/AshenAF92/crimesight-revival/wiki/Home-ES) · [English](https://github.com/AshenAF92/crimesight-revival/wiki/3D-models-and-new-characters)

## Modelos 3D

Pon a los personajes tus propios modelos 3D y animaciones desde **Mods → Modelos**.

- Mete archivos `.fbx` o `.glb` (o una subcarpeta con un modelo y sus texturas) en `mods\models\` y elige a
  qué personaje sustituye cada uno. Los modelos humanoides (Mixamo, VRChat/Unity, VRoid, Blender, DAZ,
  MMD…) se ajustan solos, y en ellos se ven las animaciones del juego.
- La fila de cada personaje también muestra los modelos de **Sherlock** y **Moriarty** del juego, y la del
  **Traidor** admite el modelo de la **Superviviente**. Cada fila solo muestra los modelos que le van.
- **Sherlock** y **Moriarty** también tienen su propia fila: sus escenas, diálogos e imágenes usan el modelo nuevo.
  En las escenas 3D pone las caras del original si el modelo trae sus propias expresiones (shape keys).
- Un personaje con el modelo de otro mantiene las proporciones de ese modelo, y lo que sujeta se queda en
  sus manos.
- **Tus propias animaciones:** sustituye el reposo, el andar o el correr de cualquier personaje por una
  animación `.fbx` o `.glb` (por ejemplo de Mixamo), en los modelos del juego o en los tuyos.
- Los materiales transparentes (cristal, lentes…) mantienen su transparencia, también en los modelos `.fbx`.
- Los ojos del asesino se vuelven rojos como los de los originales si los del modelo son un material o una
  malla aparte con «eye» o «iris» en el nombre (EyeWhite, EyeIris…).
- Para que encajen perfectos, el lanzador crea un esqueleto por personaje a partir de tu copia del juego. El
  `README.txt` de la carpeta de modelos explica cómo usarlo en Blender.
- **Se comparten con la sala:** en una sala todos ven los modelos de todos los que están en ella. Si dos
  jugadores cambian el mismo personaje, gana el que entró antes en la sala (el anfitrión cuando juegas en su
  servidor). Si entras en el servidor de alguien, el anfitrión necesita la recarga en caliente activada. Los
  modelos descargados se borran al salir.

## Personajes nuevos

Un modelo también puede ser un **personaje nuevo** (**Mods → Modelos → Personajes nuevos**) en vez de
sustituir a uno:

- Entra en el sorteo de cada partida: en cada partida salen 6 de los personajes activados, y los originales
  y los nuevos tienen la misma probabilidad.
- Ponle un nombre, un retrato, sus propias frases para cada situación y las animaciones de cualquier
  personaje del juego (**Animaciones de**) o las tuyas. Sin nombre o sin frases, usa los del personaje cuyo
  sitio ocupa; sin retrato, se hace uno a partir de su modelo.
- Siempre juega como el personaje cuyo sitio ocupa.
- Los personajes nuevos se comparten con la sala igual que los modelos.
- Un personaje nuevo también puede ser de tipo **Traidor**: entra en el sorteo del traidor con la misma
  probabilidad que el original. En las partidas se sigue llamando el Traidor.

## Selección de personajes

El botón **Selección de personajes** de la sala de espera del juego (junto a «Manual online») enseña a todos
los personajes con su retrato, su nombre y su modelo 3D girando. El anfitrión (en otros servidores, quien creó la sala)
marca quién puede salir (mínimo 6), y se guarda para la próxima vez. Los demás pueden verlo, pero no cambiarlo. En las salas de
Project Winter también muestra los traidores.

Siguiente: **[Creador de escenarios](https://github.com/AshenAF92/crimesight-revival/wiki/Creador-de-escenarios)**.
