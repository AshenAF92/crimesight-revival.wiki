# Jugar con mando

[← Inicio](https://github.com/AshenAF92/crimesight-revival/wiki/Home-ES) · [English](https://github.com/AshenAF92/crimesight-revival/wiki/Controller)

CRIMESIGHT se diseñó para jugarse con ratón, pero con Revival puedes jugar con mando: Xbox, DualSense
(PS5), DualShock (PS4), Switch Pro, Steam Deck y similares. El mando mueve un cursor por la pantalla, la
barra de ayuda de abajo muestra los botones de tu mando y hay vibración en los momentos clave.

## 1. Lo que necesitas

- **La recarga en caliente (BepInEx)** activada en **Mods** del lanzador. Es lo que añade los controles
  de mando al juego.
- **Abrir el juego desde Steam**, como siempre (el lanzador ya lo hace).
- **Steam Input con la plantilla «Mando»**, salvo que uses un mando de Xbox (paso 2).

## 2. Configurar Steam (una sola vez)

El juego entiende los mandos como un **mando de Xbox**. Los de Xbox funcionan tal cual; para los demás,
Steam hace de traductor con **Steam Input**. El problema es que, de serie, Steam traduce el mando de
CRIMESIGHT a **teclado y ratón** (el stick derecho mueve el ratón, R2 y L2 hacen clic…). Hay que decirle
que lo presente como un mando:

1. En la **biblioteca de Steam**, entra en **CRIMESIGHT**.
2. Pulsa el **icono del mando** (a la derecha, junto al engranaje) → **Configuración del mando**.
3. Comprueba que Steam Input está **activado** para tu mando (no lo desactives: sin Steam Input, Windows
   no presenta los mandos de PlayStation ni de Switch como un mando que el juego entienda).
4. Pulsa la **plantilla actual** (arriba) → pestaña **Plantillas** → elige **Mando** (*Gamepad*) →
   **Aplicar**.

Si en la pestaña **Comunidad** ves una configuración llamada **«CRIMESIGHT Revival – Mando»**, también
vale: es la misma plantilla ya preparada.

**En Steam Deck** es igual: botón ⋯ (o el icono del mando en la página del juego) → **Configuración del
mando** → plantilla **Mando**.

Para comprobarlo: abre el juego y mueve el **stick izquierdo**. Si mueve el cursor, está bien. Si es el
derecho el que mueve el cursor, Steam sigue usando la plantilla de teclado y ratón.

## 3. Botones

| Acción | Xbox | PlayStation | Switch |
|---|---|---|---|
| Mover el cursor | Stick izquierdo | Stick izquierdo | Stick izquierdo |
| Clic: seleccionar, confirmar, pulsar botones | **A** | **✕** | **B** |
| Clic derecho: cancelar, o indicadores sobre un personaje | **B** | **○** | **A** |
| Menú de indicadores y stickers | **X** | **□** | **Y** |
| Ver a los sospechosos | **Y** | **△** | **X** |
| Mover la cámara (en partida) | Stick derecho | Stick derecho | Stick derecho |
| Desplazar listas (menús, ajustes de sala, Registro) | Stick derecho | Stick derecho | Stick derecho |
| Girar la cámara | **LB / RB** | **L1 / R1** | **L / R** |
| Alejar / acercar la cámara | **LT / RT** | **L2 / R2** | **ZL / ZR** |
| Finalizar turno (en la fase de acción, Omitir acción) | **Menú** (≡) | **Options** | **+** |
| Abrir o cerrar el Registro | **Vista** | **Share / Create** | **−** |
| Flechas | Cruceta | Cruceta | Cruceta |
| Velocidad del cursor | Pulsar el stick izquierdo (**L3**) | Pulsar el stick izquierdo (**L3**) | Pulsar el stick izquierdo |
| Velocidad de la cámara | Pulsar el stick derecho (**R3**) | Pulsar el stick derecho (**R3**) | Pulsar el stick derecho |

En la columna de Switch van los botones **por posición**, que es lo que hace Steam con la plantilla Mando:
el de abajo hace clic, el de la derecha cancela.

El botón de **Finalizar turno** pulsa el botón de la pantalla por ti: no hace falta llevar el cursor
hasta arriba. Si el botón está apagado (por ejemplo, porque ya has terminado), no hace nada.

El stick derecho cambia de función solo: **en partida mueve la cámara**; en los menús, en los ajustes de
la sala (la lista de escenarios, por ejemplo) y con el **Registro** abierto, **desplaza la lista** como la
rueda del ratón. Cuanto más lo inclinas, más rápido.

La información de cada personaje (F1 a F6) sigue estando en el teclado.

### Velocidades

Al pulsar **L3** cambia la velocidad del cursor y al pulsar **R3** la de la cámara: **lenta → media →
rápida**. El mando vibra 1, 2 o 3 veces para decirte en cuál estás. Se guarda para la próxima vez.

La cámara es analógica: cuanto menos inclines el stick derecho, más despacio se mueve.

## 4. Menús y ventanas

Fuera de la partida (y en las ventanas propias de Revival), cada botón que puedes pulsar enseña el icono de
tu mando justo delante de su texto (**B** no lleva).

| Dónde | Botones |
|---|---|
| Cualquier menú o ventana | **Start** acepta, **B** vuelve o cierra |
| Sala de espera | **Start** empieza la partida, **B** sale, **Back** abre los ajustes de partida |
| Sala de espera, jugadores | **Y** elige jugador, **cruceta izquierda** lo expulsa (en una IA, abre su dificultad), **cruceta derecha** añade jugadores, **cruceta abajo** quita los huecos vacíos |
| Ventana de dificultad de la IA | **Y** solo esta IA / todas, **X** libera el sitio, **B** cancela |
| Pantalla de inicio | **Start** Jugar, **Back** Perfil |
| Ajustes | **LB / RB** cambian de pestaña, **Back** restablece |
| Perfil | **Y** cambia el avatar, **Back** enseña tus resultados |
| Selección de sala | **Y** te rinde en la partida asíncrona que señalas |
| Ajustes del sistema en una partida asíncrona | **Y** Salir por ahora |
| Selección de personajes | **Start** guarda (anfitrión), **B** cancela, **LB / RB** cambian de página |
| Lista de repeticiones | **Cruceta arriba / abajo** repetición siguiente / anterior, **cruceta izquierda / derecha** la repetición, su candado o su Eliminar, **Start** confirma la eliminación, **B** cierra |
| Viendo una repetición | **Cruceta izquierda / derecha** turno anterior / siguiente (en el último, **derecha** muestra el final), **X** Cambiar visualización de indicador, **B** Abandonar |
| Mods de una sala (antes de entrar) | **Start** descarga y entra, **B** no entra |
| Votación de rendición de tu compañero | **Start** sí, **B** no |
| Rueda de ajustes (la llave inglesa en la partida) | **Cruceta arriba** |
| Diálogo de un personaje | **B** lo salta |
| En la partida | **Cruceta izquierda / derecha** cambia de personaje |

## 5. Iconos en pantalla

Mientras juegas con mando, la barra de ayuda de abajo cambia las teclas por los **botones de tu mando**
(Xbox, PlayStation o Switch, según el mando conectado; aunque Steam Input lo haga pasar por uno de Xbox,
Revival le pregunta a Steam cuál es de verdad). Si tocas el ratón o el teclado, vuelve a mostrar
las teclas.

Así queda la barra con un mando de PlayStation:

> □ : Usar icono/sticker · ○ : Cancelar · R : Mover la cámara · L1 R1 : Girar la cámara · L2 R2 :
> Acercar/Alejar la cámara · △ : Ver a los sospechosos

Las acciones que no se pueden usar en ese momento (como Cancelar) salen apagadas, igual que con teclado.

Si salen los iconos de otra marca, puedes fijarlos: en la carpeta del juego, abre
`BepInEx\csr_live\pad.txt` y pon como tercer valor `xbox`, `ps` o `sw` (por ejemplo `1,1,ps`).

## 6. Vibración

| Momento | Vibración |
|---|---|
| Eliges un personaje | Toque corto |
| Le confirmas una orden | Toque un poco más marcado |
| Dos personajes se quedan a solas y uno lleva un arma | **Latido**, hasta que empiezan a hablar |
| …y es una ejecución | El latido sigue hasta el **golpe**, que vibra fuerte |
| Sherlock aparece para hacer su deducción | Vibración normal |

Con mandos de PlayStation y Switch, Steam pasa la vibración al mando; si no notas nada, revisa que la
vibración esté activada en la configuración del mando de Steam.

## Si algo no va

- **El stick derecho mueve el cursor y R2/L2 hacen clic:** Steam sigue con la plantilla de teclado y
  ratón. Repite el paso 2.
- **El mando no hace nada:** comprueba que Steam Input está activado para tu mando y que la recarga en
  caliente está activada en Mods. En el registro de BepInEx (`BepInEx\LogOutput.log`) debe aparecer
  «[Pad] controller connected».
- **Sin iconos de mando abajo:** se cargan unos segundos después de abrir el juego; mueve el stick para que
  la barra se actualice. En el registro de BepInEx debe aparecer «[Pad] controller icons ready».
- **Salen los iconos de Xbox con un mando de PlayStation o Switch:** en el registro debe aparecer «Steam
  says the controller is of type…». Si no aparece, fíjalos a mano con `pad.txt` (paso 5).
- **Start no termina el turno:** solo funciona cuando el botón «Finalizar turno» de la pantalla está
  encendido.
