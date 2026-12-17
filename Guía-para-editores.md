*[English version](Editor-guide)*

Esta guía explica cómo traducir y revisar subtítulos en Pautado. Usa los textos de la interfaz en español; si la tienes en inglés, cámbiala en el menú de idioma de la cabecera.

## Cómo se organiza el trabajo

- **Proyecto**: una serie, una película o cualquier producción. Tiene sus miembros y sus normas de subtitulado.
- **Vídeo**: cada episodio o película del proyecto. Se pueden agrupar (por ejemplo, «Temporada 1») y numerar.
- **Traducción**: los subtítulos de un vídeo de un idioma a otro, por ejemplo *Inglés → Español*. Un vídeo puede tener varias.
- **Subtítulo**: cada línea, con su tiempo de entrada, de salida, el texto original y su traducción.

## Roles

Cada persona tiene un rol en cada proyecto. Cada rol puede hacer todo lo del anterior, y algo más:

| Rol | Qué puede hacer |
|---|---|
| **Traductor** | Traducir mientras la traducción está *En curso* y enviarla a revisión. |
| **Revisor** | Además, crear traducciones, importar archivos, editar durante la revisión, aprobar o devolver a traducción, y liberar subtítulos bloqueados. |
| **Propietario** | Además, añadir y editar vídeos, gestionar miembros e invitaciones, cambiar las normas de subtitulado y reabrir una traducción aprobada. |

## Estados de una traducción

```
En curso ──(traductor: Enviar a revisión)──▶ En revisión ──(revisor: Aprobar)──▶ Aprobada
    ▲                                            │                                  │
    └────(revisor: Devolver a traducción)────────┘◀──(propietario: Reabrir la revisión)┘
```

- **En curso**: traducen los traductores (y también revisores y propietarios).
- **En revisión**: solo pueden editar revisores y propietarios. Los traductores la ven en modo lectura.
- **Aprobada**: nadie puede editarla. Un propietario puede reabrir la revisión si hace falta un cambio.

El estado se cambia con los botones de la cabecera del editor (*Enviar a revisión*, *Aprobar*, *Devolver a traducción* o *Reabrir la revisión*); cada persona ve solo los que su rol permite.

## Empezar una traducción

1. En el vídeo, pulsa **Nueva traducción** y elige los idiomas **De** y **A** con etiquetas como `en`, `es`, `es-419` o `pt-BR`.
2. Abre la traducción y pulsa **Importar archivo** para cargar el original en **SRT** o **WebVTT**. Pautado detecta la codificación del archivo y avisa de las líneas que no ha podido leer.
3. Importar de nuevo **sustituye todos los subtítulos**, incluido el texto ya traducido; Pautado pide confirmación antes.

Solo se puede importar mientras la traducción está *En curso*, y hace falta ser revisor o propietario.

## Traducir

1. Haz clic en el texto de la columna de traducción (o en *Sin traducir*). La línea se abre para editar y queda **bloqueada** para los demás mientras la tengas abierta.
2. Escribe la traducción. Debajo verás en directo:
   - los **caracteres de cada línea** frente al máximo (CPL);
   - la **velocidad de lectura** frente al máximo (CPS).

   Se ponen en rojo cuando superan el límite.
3. Guarda:

| Acción | Botón | Teclado |
|---|---|---|
| Guardar y abrir la siguiente línea | **Guardar y siguiente** | `Ctrl` + `Enter` (`⌘` + `Enter` en Mac) |
| Guardar y quedarte en la línea | **Guardar** | `Ctrl` + `S` (`⌘` + `S` en Mac) |
| Cancelar los cambios | **Cancelar** | `Esc` |

Si abres otra línea con cambios sin guardar, Pautado guarda la anterior antes de cambiar.

### Cambiar los tiempos

Mientras editas una línea, su inicio y su fin en la columna **Tiempo** se convierten en campos. Escríbelos con el formato `horas:minutos:segundos,milisegundos`, por ejemplo `00:01:02,500`. La duración y los CPS se recalculan al escribir, y se guardan con los mismos botones. Si el fin queda antes del inicio o el formato no se entiende, Pautado avisa y no guarda.

También puedes cambiar los tiempos arrastrando en la [línea de tiempo](#la-línea-de-tiempo), o allí con el teclado.

## La línea de tiempo

Encima de la lista, la línea de tiempo muestra cada subtítulo como un bloque sobre el tiempo. En la pantalla de un ordenador se queda arriba mientras recorres la lista.

- **Cada bloque** muestra las primeras palabras de la traducción, o del original en cursiva mientras no está traducido.
- **Los subtítulos que se solapan** van en filas distintas, para que el solape se vea.
- **Avisos de calidad**: `!` marca un aviso, y `!!` con el borde rojo, un error.
- **Un subtítulo que otra persona está editando** tiene el borde discontinuo y rayas en su [color](#trabajar-en-equipo), con su nombre.
- **Debajo de la pista**, Pautado muestra el número, los tiempos y los avisos del bloque que tienes bajo el puntero o el foco del teclado.

Al elegir un bloque se selecciona su fila en la lista y la lista se desplaza hasta ella; si tienes un vídeo abierto, salta a su inicio.

El **zoom** va de todo el archivo a 5 segundos (todo el archivo, 10 min, 5 min, 1 min, 30 s, 10 s y 5 s); empieza en 1 minuto. Usa los botones **−** y **+**, las teclas `−` y `+`, o `Ctrl` (`⌘` en Mac) y la rueda del ratón.

### Mover subtítulos en la línea de tiempo

Cualquiera que pueda editar la traducción puede mover un subtítulo, salvo que otra persona lo tenga abierto.

1. Haz clic en el bloque para seleccionarlo. En sus bordes aparecen dos asas.
2. Arrastra un **asa** para mover el inicio o el fin, o arrastra el **bloque** para mover el subtítulo entero sin cambiar su duración.
3. Suelta: el cambio se guarda.

Mientras arrastras, un borde se detiene en los bordes de los subtítulos vecinos, a la separación mínima del proyecto antes o después de ellos y en el cabezal del vídeo, así que un subtítulo puede empezar justo donde has parado el vídeo. Un subtítulo no puede durar menos de 40 ms.

El cambio se guarda como un tiempo escrito a mano: Pautado bloquea la línea un momento, la comprueba y la guarda, y los demás lo ven al instante. Si es la línea que estás editando, los tiempos nuevos van a sus campos y se guardan con **Guardar**.

### Teclado en la línea de tiempo

| Acción | Teclado |
|---|---|
| Ir al subtítulo anterior o siguiente | `←` / `→` |
| Ir al primero o al último | `Inicio` / `Fin` |
| Acercar o alejar | `+` / `−` |
| Llegar a los bordes del subtítulo seleccionado | `Tab` |
| Mover el borde con el foco 40 ms | `←` / `→` |
| Mover el borde con el foco 1 s | `Mayús` + `←` / `→` |
| Mover el subtítulo seleccionado entero | `Alt` + `←` / `→` (`Opción` en Mac) |
| Deshacer los movimientos aún sin guardar | `Esc` en el borde |

Lo que mueves con el teclado se guarda cuando paras un momento o cuando sales del subtítulo.

## Ver el vídeo

Para traducir con la imagen, pulsa **Ver el vídeo** encima de la línea de tiempo y elige el archivo, o suéltalo ahí. El vídeo **se reproduce en tu equipo y nunca se sube**: cada persona abre su propia copia, y hay que volver a abrirlo al recargar la página.

- **El subtítulo aparece sobre el vídeo**: la traducción, o el original en cursiva mientras no está traducido. Mientras editas una línea, muestra tu texto según escribes.
- **La fila que está en pantalla** se marca con ▶ en la lista, y una línea en la línea de tiempo sigue la reproducción.
- **Al abrir una línea**, o elegirla en la línea de tiempo, el vídeo salta a su inicio.
- **Cambiar vídeo** y **Cerrar vídeo** están debajo del reproductor.

Usa un archivo **MP4 (H.264)** o **WebM**. Si tu navegador no puede reproducirlo, Pautado te lo dice; prueba con otra versión del vídeo en uno de esos formatos.

## Encontrar líneas

- **Filtros**: *Todos*, *Sin traducir*, *Con avisos* y *Editados por mí*, cada uno con su número.
- **Buscar**: el cuadro de búsqueda encuentra texto en el original y en la traducción, sin distinguir mayúsculas ni acentos, y se combina con el filtro elegido. `Esc` lo vacía. La línea que estás editando no desaparece aunque no coincida.

El contador de la cabecera (*12/340 traducidos*) muestra el avance.

## Avisos de calidad

Pautado revisa cada subtítulo con las normas del proyecto y muestra los avisos bajo la línea. Los valores por defecto son:

| Aviso | Por defecto |
|---|---|
| Velocidad de lectura | máx. 17 CPS |
| Caracteres por línea | máx. 42 |
| Líneas por subtítulo | máx. 2 |
| Tiempo en pantalla | entre 0,833 s y 7 s |
| Separación con el anterior | mín. 83 ms |
| Solapamiento con el anterior | no permitido |
| Termina antes de empezar | no permitido |

Un propietario puede cambiar estos límites en **Ajustes → Normas de subtitulado** del proyecto. El filtro *Con avisos* muestra solo las líneas con algún problema.

## Trabajar en equipo

Pautado funciona en tiempo real: los cambios de los demás aparecen en tu pantalla sin recargar.

- **Quién está**: la cabecera muestra un círculo con las iniciales de cada persona que tiene la traducción abierta, en su color, y se actualiza según entran y salen.
- **Cada persona tiene su color**: lo usan la etiqueta *«está editando»*, la barra junto a la fila que tiene abierta y su bloque en la línea de tiempo. Es el mismo en todos los proyectos salvo que coincida con el de otro miembro: entonces lo conserva quien tiene la cuenta desde hace más tiempo, y la otra persona recibe uno libre. En un proyecto de hasta ocho personas nadie comparte color.
- **Una línea que otra persona está editando** muestra *«Ana está editando»* y no se puede abrir hasta que la guarde, la cancele o cierre la pestaña.
- **Un revisor puede liberar** una línea bloqueada con **Liberar**, por ejemplo si alguien la dejó abierta y se fue.
- **Si te quitan la línea mientras la editas**, verás *«Ana ha tomado este subtítulo. Copia tu texto antes de cerrar.»* Tu borrador sigue ahí para que lo copies.
- **Si alguien guardó la misma línea mientras la tenías abierta**, al guardar Pautado no sobrescribe su versión: te enseña su texto y te pide que revises el tuyo y vuelvas a guardar.
- **Si la traducción cambia de estado** y ya no puedes editar, tu edición se cierra con un aviso.
- **Sin conexión**: si se corta la conexión, un aviso lo indica y los cambios de los demás se pausan hasta que vuelva.

## Descargar los subtítulos

**Descargar** ofrece la **traducción** o el **original**, en **SubRip (.srt)** o **WebVTT (.vtt)**. En la traducción, las líneas sin traducir se omiten.

## Invitar a alguien (propietarios)

En **Miembros** del proyecto:

- **Añadir a alguien con cuenta**: escribe su correo electrónico y elige su rol.
- **Invitar con un enlace**: elige el rol, cuántos días vale y cuántas personas pueden usarlo. Copia el enlace al crearlo, porque no se vuelve a mostrar. Quien lo abra puede unirse aunque aún no tenga cuenta. Los enlaces se pueden **revocar** en cualquier momento.

Desde ahí también se cambia el rol de cada miembro o se le quita del proyecto. Sus ediciones anteriores se conservan.

## Tu cuenta

En **Tu cuenta** puedes cambiar tu nombre y tu contraseña, cerrar la sesión en todos tus dispositivos, **descargar una copia de tus datos** y eliminar tu cuenta.
