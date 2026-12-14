# Stickers, avatares y cursor

[← Inicio](https://github.com/AshenAF92/crimesight-revival/wiki/Home-ES) · [English](https://github.com/AshenAF92/crimesight-revival/wiki/Stamps-avatars-and-cursor)

Añade tus propios stickers y avatares al juego. **Son huecos nuevos:** los del juego (también los de pago,
que siguen dependiendo de tenerlos en Steam) no se tocan nunca.

## Cómo añadirlos

1. En el lanzador, pulsa **Mods → Abrir carpeta de mods** (`%APPDATA%\CrimeSightRevival\mods`). Viene
   preparada con sus carpetas y un `README.txt`.
2. Mete tus imágenes (PNG, JPG, WEBP…) en `stamps\` y/o `avatars\`.
3. Juega. Con el juego abierto, los cambios aparecen en unos segundos.

```
mods\
  stamps\          01_saludo.png, ¡Buenas noches!.png…
  avatars\         yo.png
  mod.json         el nombre y el autor de tus mods, y los mensajes de tus stickers
  models\          tus modelos 3D, esqueletos, animaciones e imágenes
  cursor\          tu cursor propio
  stages\          los escenarios que guardas en el Creador de escenarios
```

- **Cualquier imagen sirve.** Se ajusta al tamaño del juego (stickers de 128×128 con su borde blanco,
  avatares de 256×256 colocados como los originales). Una **lámina con muchos stickers** en cuadrícula se
  separa sola, y si la imagen no tiene transparencia se le quita el fondo. Los avatares que llegan hasta los
  bordes van en un círculo para que encajen en todos los marcos.
- **El mensaje del sticker** (lo que sale en el registro: «Amras: ¡Buenas noches!») es el nombre del
  archivo; un número delante (`01_`) solo sirve para ordenar. Para signos que Windows no deja en los nombres
  (`? : " *`), escríbelo en **Mods → Stickers y avatares → Mensajes**.
- **Equivale a…:** elige para cada sticker a qué sticker del juego equivale, para que las IA puedan
  contestarle. Si lo dejas vacío, no contestan.
- **Activa o desactiva tus stickers o tus avatares** con su interruptor en **Mods → Stickers y avatares**.
- Tu rueda de stickers y el avatar elegido **se conservan** aunque añadas imágenes, cambies mensajes o se
  actualice el lanzador. Solo se quita un sticker si borras o renombras su imagen (el juego pone «Hola» en
  su hueco).

## En salas de otros

- Al unirte a una sala que usa stickers, avatares o modelos 3D que no tienes (desde la lista de salas, una
  invitación, su ID o la partida rápida), el juego pregunta antes: **Descargar y unirme** o **No unirme**. Sus mods se descargan como temporales y se borran
  al salir.
- Tus stickers y avatares van contigo: los ve todo el mundo en la sala (si entras en el servidor de alguien,
  el anfitrión necesita la recarga en caliente activada).
- Los cambios de mods nunca se aplican en mitad de una partida: esperan al menú, para que todos tengan la
  misma lista.

## Cursor propio

**Mods → Ajustes → Cursor → Elegir imagen…** convierte cualquier imagen en tu cursor del ratón; después
elige su punto de clic (la punta o el centro). Solo lo ves tú.

Siguiente: **[Modelos 3D y personajes nuevos](https://github.com/AshenAF92/crimesight-revival/wiki/Modelos-3D-y-personajes-nuevos)**.
