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
