[English](Viewing) · **Español**

# Visualización

CyberViewer abre las imágenes compatibles con rapidez y mantiene ágil la navegación por carpetas gracias a la barra lateral de miniaturas, el zoom, el desplazamiento y los modos de pantalla completa. Las imágenes, los videos locales y el audio se abren en pestañas multimedia con restauración opcional de la sesión; los videos y las playlists de YouTube se reproducen en el reproductor oficial incrustado en una vista aislada.

---

## Apertura de imágenes

### Métodos

| Método | Descripción |
|---|---|
| **Archivo > Abrir imágenes, videos o audio** | Selecciona un archivo multimedia compatible. |
| **Arrastrar y soltar** | Suelta una imagen o una carpeta sobre el visor. |
| **Ctrl+V** | Pega una imagen desde el portapapeles. |
| **Línea de comandos** | Ejecuta `CyberViewer.exe "ruta\a\imagen.png"`. |
| **Menú contextual del Explorador** | Haz clic derecho en una imagen compatible y elige la entrada de vista previa para abrirla en CyberViewer. |

### Pantalla de bienvenida

Sin archivos abiertos, o en una pestaña abierta con **+** o `Ctrl+T`, el visor muestra la pantalla de bienvenida. La pestaña se etiqueta **Inicio** y reúne los puntos de entrada principales en un solo lugar:

![Pestaña Inicio con los botones Abrir, Pegar imagen y Enlace de YouTube y el panel Recientes con pestañas Archivos y Cerradas y miniaturas de archivos](images/wiki-viewing-home-es.png)

*Pestaña Inicio con los accesos Abrir, Pegar imagen y Enlace de YouTube y el panel Recientes con pestañas Archivos y Cerradas y miniaturas de archivos.*

- El gran **icono de soltar** abre el diálogo de archivos, y al pasar el cursor por él o enfocarlo se despliega un flyout con los formatos compatibles agrupados en insignias de imagen, video y audio.
- **Pegar imagen** (`Ctrl+V`) carga una imagen desde el portapapeles. Cuando el portapapeles contiene un enlace de YouTube y ninguna imagen, el botón pasa a llamarse **Pegar enlace de YouTube** y abre el enlace en el visor de YouTube.
- **Enlace de YouTube** (`Ctrl+L`) abre el diálogo de enlaces de YouTube, así puedes ver un video o una playlist sin abrir ningún archivo. El botón dedicado se oculta mientras el botón de pegar está en modo enlace, porque ambos hacen lo mismo.
- Cuando hay elementos recientes, junto a la tarjeta de bienvenida aparece un panel colapsable de **Recientes** con imágenes y medios locales, además de videos y playlists de YouTube reproducidos correctamente. Cada fila muestra una miniatura cuando está disponible, y las playlists usan el título real resuelto desde YouTube. Selecciona una entrada para reabrirla o contrae el panel para volver a centrar la tarjeta. El panel alterna entre **Archivos** y **Cerradas**: la segunda lista muestra las pestañas cerradas hace poco y reabre la seleccionada, y cada lista tiene su propia acción de limpieza con confirmación inline. El panel completo se puede ocultar desde Configuración.
- Las vistas previas recientes tienen su propia carpeta de caché: se depura cuando las entradas salen de la lista, se limpia al iniciar y se incluye al borrar la caché de miniaturas.
- La barra lateral permanece cerrada y su botón permanece oculto en esta pantalla porque aún no hay archivos que listar.

### Archivos no disponibles

Cuando un archivo no se puede mostrar, un banner de error a todo lienzo reemplaza la imagen. Aparece cuando el archivo está dañado, no es una imagen real o usa un contenedor no compatible, cuando el archivo de una pestaña restaurada ya no existe en el disco, o cuando un códec de audio o video no es compatible o el archivo está dañado.

El banner muestra el nombre del archivo y el motivo del fallo, con dos acciones:

- **Localizar archivo** reconecta una pestaña cuyo archivo se movió o renombró, apuntando a su nueva ubicación (se muestra cuando el archivo falta).
- **Abrir otro archivo** abre el diálogo de archivos para cargar otra cosa.

Mientras el banner está visible, la barra de acciones, la de estado, la barra lateral y las flechas de navegación se ocultan, y el paneo, el zoom y el doble clic no tienen efecto porque no hay imagen que tratar.

- Los menús y los atajos de teclado siguen funcionando, así que Abrir, Propiedades, Mover a la Papelera y Mostrar en Carpeta siguen al alcance.
- Todo vuelve a la normalidad cuando la pestaña muestra un archivo válido de nuevo, incluido un panel de barra lateral que estuviera abierto.

### Formatos compatibles

| Formato | Extensiones |
|---|---|
| **JPEG** | `.jpg`, `.jpeg` |
| **PNG** | `.png` |
| **GIF** | `.gif` |
| **WebP** | `.webp` |
| **BMP** | `.bmp` |
| **TIFF** | `.tiff`, `.tif` |
| **Icono** | `.ico` |
| **AVIF** | `.avif` |

### Protocolo de transmisión propio

CyberViewer usa un protocolo propio `cvlocal://`:

- Los datos de la imagen se transmiten por flujo en lugar de leerse como un único búfer grande.
- Los archivos grandes pueden empezar a abrirse sin ocupar innecesariamente toda la memoria disponible.
- Una lista de rutas permitidas restringe el acceso a imágenes existentes y a sus carpetas aprobadas.

Cuando se abre una imagen desde el disco, CyberViewer la muestra primero y carga los archivos vecinos para la barra lateral después.

### Cambios externos en archivos

CyberViewer comprueba el tamaño y las fechas de la imagen activa cuando la ventana recupera el foco, vuelve a hacerse visible tras restaurarse o cuando activas su pestaña. No sondea carpetas ni compara el contenido de los archivos en segundo plano.

- Una imagen sin ediciones pendientes se recarga automáticamente cuando su archivo cambia en el disco, incluida su vista previa en la barra lateral.
- Si la imagen tiene ediciones pendientes, CyberViewer conserva esas ediciones y su historial de Deshacer/Rehacer, y muestra una advertencia en lugar de reemplazarlas. Guarda o descarta las ediciones para cargar la versión externa.
- Las pestañas duplicadas limpias del mismo archivo se actualizan juntas. Las duplicadas con ediciones pendientes conservan sus píxeles actuales.
- Una imagen eliminada se marca como ausente y se recarga si el archivo vuelve a aparecer.
- Un sobrescritura muy rápida que conserve tanto el tamaño del archivo como sus fechas puede que no se detecte.

---

## Exploración de carpetas

![Visor principal con la barra lateral de miniaturas, pestañas de imágenes y barra de estado](images/wiki-viewing-workspace-es.png)

*Visor principal con la barra lateral de miniaturas abierta, tres pestañas de imágenes y la barra de estado.*

### Barra lateral de miniaturas

La barra lateral de miniaturas ofrece:

- Carga diferida para carpetas grandes.
- Carga prioritaria de la imagen activa.
- Un indicador de escaneo estilo radar con progreso.
- Escaneo en segundo plano que se pausa brevemente mientras interactúas con el lienzo.
- El nombre del archivo bajo cada vista previa. El tooltip de la tarjeta muestra la ruta completa; si el nombre no cabe, se desplaza al pasar el cursor y la preferencia de movimiento reducido desactiva ese desplazamiento.
- **Tarjetas compactas en la barra lateral**, disponible en **Configuración > Interfaz** y en el menú contextual de una miniatura, oculta las franjas de nombre para que quepan más archivos. Al pasar el cursor sobre una tarjeta aparece su nombre completo.
- **Mantener el estado del panel por pestaña**, activado por defecto en **Configuración > Interfaz**, conserva el panel abierto o cerrado en cada pestaña y evita escaneos innecesarios.
- **Orden de la carpeta**, que se cambia al vuelo desde el selector y el botón de dirección al pie de la barra lateral, ordena la carpeta por nombre, fecha de modificación, fecha de creación, tamaño o tipo de archivo (extensión), en orden ascendente o descendente. Las mismas opciones están en **Configuración > Interfaz**. El orden rige tanto las tarjetas de la barra lateral como la navegación anterior/siguiente, y el archivo abierto sigue seleccionado al cambiarlo.
- El clic derecho sobre una tarjeta la resalta con el color de acento activo y abre el menú contextual de la tarjeta. **Propiedades** abre el panel de Propiedades para el archivo de esa tarjeta sin cambiar la imagen abierta.
- Transiciones deslizantes al abrir y cerrar. Las pestañas con la barra lateral cerrada llevan un marcador con un tooltip explicativo.
- Una vista de Favoritos que muestra las imágenes marcadas en el panel. Ábrela o ciérrala desde el interruptor de estrella de la barra de título o el menú Favoritos; al cerrarla vuelves a la imagen de la carpeta que estabas viendo antes.

### Navegación

| Acción | Descripción |
|---|---|
| **Flechas** | Ir a la imagen anterior o siguiente. |
| **Clic en la barra lateral** | Saltar a cualquier imagen de la carpeta actual. |
| **Controles Ir al Principio / Ir al Final** | Saltar a la primera o a la última imagen. |
| **Espacio** | Ir a la imagen siguiente, o reproducir y pausar una presentación. |

Por defecto, las imágenes se ordenan de forma natural, así que nombres como `image2` e `image10` aparecen en el orden esperado. Elegir otro orden de carpeta reordena la barra lateral y la secuencia anterior/siguiente sin volver a abrir el archivo actual.

### Caché de miniaturas

- Caché estilo LRU limitada a 200 MB o 2.000 miniaturas generadas.
- Se ejecutan hasta tres trabajos de miniaturas en paralelo.
- La imagen activa tiene prioridad sobre la generación masiva de miniaturas.
- Las miniaturas de GIF y AVIF usan un decodificador del navegador cuando no hay compatibilidad nativa.
- Borra las miniaturas generadas en Configuración > Respaldo y datos. Se vuelven a crear cuando hacen falta.

---

## Pestañas de imágenes

Varias imágenes se abren lado a lado en pestañas:

- Abre más imágenes desde el selector de archivos, arrastrando y soltando o desde el menú contextual de las miniaturas.
- Los archivos repetidos se abren en pestañas independientes por defecto. Activa **Reutilizar una pestaña abierta para el mismo archivo** para cambiar a la existente en su lugar.
- Las pestañas nuevas y reabiertas siguen **Configuración > Interfaz > Abrir pestañas nuevas junto a la actual**. Desactiva el ajuste para colocarlas al final; las posiciones explícitas al soltar siempre tienen prioridad.
- Reordena las pestañas, búscalas por nombre o ruta y reabre las pestañas cerradas con `Ctrl+Shift+T`.
- Cada pestaña conserva su propio zoom, desplazamiento, rotación pendiente e historial de Deshacer/Rehacer en memoria.
- La navegación por carpetas se queda en la pestaña actual; usa el menú contextual de las miniaturas o el clic central para abrir otra pestaña.
- Una pestaña con cambios sin guardar permanece abierta al navegar a otra imagen.
- Los iconos opcionales de tipo multimedia distinguen imágenes, video, audio y YouTube en la barra de pestañas y en el selector. Actívalos en **Configuración > Interfaz**. La pestaña de Favoritos conserva siempre su estrella en ambos lugares.
- **Configuración > General > Recordar el estado de reproducción entre pestañas** está activado por defecto: una pestaña multimedia en reproducción continúa al volver a ella, mientras que una pausada sigue pausada.
- Soltar archivos en el centro abre nuevas pestañas por defecto; puedes cambiarlo para reemplazar la pestaña actual. Soltar directamente sobre la barra de pestañas siempre abre los archivos en la posición donde los sueltas.

El menú contextual de las pestañas y el pie del selector ofrecen **Cerrar pestañas duplicadas**, que elimina una pestaña por grupo de archivos. Cuando la barra desborda, la rueda del ratón la desplaza suavemente, las flechas de los bordes siguen disponibles y los bordes recortados se difuminan. Los tooltips de las pestañas se cierran al abrir un menú contextual.

La barra de pestañas también ofrece más funciones: el botón **+** abre la pantalla de bienvenida en una pestaña nueva (`Ctrl+T`, etiquetada **Inicio**) y abrir un archivo desde ella reemplaza el marcador, mientras que el botón de lista (`Ctrl+K`) abre el selector con búsqueda.
El doble clic en la zona vacía abre más archivos; el clic derecho en una pestaña ofrece Añadir a Favoritos, Copiar nombre del archivo, Copiar ruta del archivo, Mostrar en explorador, cerrar, cerrar a la izquierda, cerrar a la derecha y cerrar duplicadas; el clic derecho en la zona vacía ofrece nueva pestaña, buscar pestaña, reabrir una pestaña cerrada o cerrarlas todas.
Con una pestaña enfocada, las flechas, `Inicio`, `Fin` y `Delete` recorren la barra.

Los atajos de las pestañas están en [Atajos de teclado](Keyboard-Shortcuts-es).

---

## Reproducir videos

Los videos se reproducen en la misma ventana con controles compactos superpuestos que se ocultan durante la reproducción:

- Haz clic en el video para pausar o reanudar y doble clic para ir a pantalla completa.
- Usa los botones Anterior y Siguiente para saltar entre los videos de la carpeta.
- Las flechas laterales del visor de imágenes siguen visibles en los reproductores y avanzan por la lista de archivos de la pestaña exactamente igual que sobre una imagen. Se desvanecen junto con el resto de los controles de reproducción.
- El panel de velocidad del menú **…** ofrece de 0,25× a 3× con indicador, deslizador y presets; cámbialo en ciclo con `>` / `<`.
- Al pasar el puntero por la barra de progreso se muestra la marca de tiempo y una vista previa del fotograma.
- Las preferencias de loop, volumen, silencio, velocidad y reproducción automática se conservan entre sesiones.

Los atajos de teclado para video y audio están en [Atajos de teclado](Keyboard-Shortcuts-es).

---

## Reproducir audio

CyberViewer reproduce archivos MP3, WAV, FLAC, Ogg Vorbis, Opus, AAC y M4A sin conversión. Es posible que no se admitan perfiles de códec inusuales dentro de estos contenedores.

- La barra de progreso muestra la forma de onda de toda la pista, decodificada una vez desde el archivo, con la parte reproducida resaltada y un cursor que marca la posición. Al pasar el cursor aparece la marca de tiempo de esa posición.
- Las pistas de más de 160 MB conservan la barra simple. La forma decodificada se guarda por archivo, así que volver a una pista la redibuja al instante.
- El audio comparte los controles del reproductor de video, los atajos de teclado, el volumen, el loop y la velocidad. Los controles permanecen visibles en modo ventana; solo se ocultan automáticamente en pantalla completa.
- Anterior y Siguiente se mantienen entre archivos de audio y reemplazan la pestaña actual por defecto; usa el menú del reproductor para abrir las pistas vecinas en pestañas nuevas.
- Las etiquetas de título, artista o álbum sustituyen el nombre del archivo en el rótulo y muestran los detalles disponibles. La carátula integrada aparece junto al rótulo y en las tarjetas de la barra lateral, incluida la encontrada durante los escaneos en segundo plano. La lectura se realiza después de iniciar la reproducción para no retrasarla.
- Haz clic en el título de la pista o en su carátula para abrir **Propiedades** del archivo en reproducción, el mismo inspector que abre `P`.
- Elige Espectro, Osciloscopio, Forma de onda, Radial, Partículas, Aurora, Túnel, Relieve, Hélice, Matriz, Prisma o Efectos desactivados. Las flechas junto al selector, `V` y `Shift+V`, recorren los estilos; la elección se recuerda.
- El **Ecualizador** de la barra de herramientas ofrece diez bandas, preamplificador, limitador, seis preajustes, mezclas personalizadas reutilizables, restablecimiento y omisión del procesamiento DSP para audio y video locales. YouTube queda excluido.
- Prisma convierte la forma de onda en vivo en un haz entrante y divide el espectro de frecuencias en cintas de colores.
- Forma de onda desplaza una envolvente estilo editor con cuerpo RMS y topes de pico alrededor de un eje central. Las visualizaciones reaccionan a la pista, se detienen al ocultar la app y permanecen estáticas cuando el movimiento reducido está activado.

---

## Propiedades multimedia

Abre **Propiedades** para imágenes, videos locales, audio o elementos de YouTube y consulta el origen y los metadatos relevantes. También puedes abrirlo desde el menú contextual de una tarjeta de la barra lateral para consultar el archivo de esa tarjeta sin cambiar la imagen abierta. Las vistas previas de video local usan un fotograma del archivo y las de YouTube muestran la miniatura cuando está disponible. Las propiedades de una playlist incluyen la posición actual y el total cuando se conocen. Hay acciones para copiar la ruta o el enlace de origen y un resumen conciso.

---

## Restaurar la sesión anterior

Activa **Configuración > General > Restaurar sesión anterior** para recuperar la sesión previa al iniciar CyberViewer:

- Vuelven el orden de las pestañas, la imagen activa, las vistas, las rotaciones pendientes y las imágenes pegadas.
- Los archivos que faltan permanecen en sus pestañas y se pueden localizar de nuevo.
- Los datos de la sesión se guardan localmente y por separado de las copias de configuración; desactivar la opción elimina la sesión guardada.
- Las instantáneas de Deshacer/Rehacer no forman parte de la sesión y solo vuelven a estar disponibles tras una nueva edición en esa pestaña.

---

## Zoom y desplazamiento

### Rango de zoom

- **Mínimo:** 5 %
- **Máximo:** 2000 %
- **Vista 1:1:** 100 % de los píxeles mostrados de la imagen, calibrada para el escalado de pantalla de Windows.

### Métodos de zoom

| Método | Acción |
|---|---|
| **Rueda del ratón** | Amplía o reduce alrededor de la posición del puntero. |
| **Teclas + / -** | Amplía o reduce alrededor del centro del visor. |
| **Controles de zoom** | Botones de la barra inferior o deslizador de zoom. |
| **`B` / `0`** | Ajusta la imagen al visor. |
| **`A`** | Muestra la imagen a su tamaño original (1:1). |
| **Doble clic** | Ejecuta la acción configurada para el doble clic. |

### Modos de zoom

| Modo | Descripción |
|---|---|
| **Ajustar a ventana** | Escala la imagen al área disponible del visor. |
| **Tamaño original** | Muestra la imagen en 1:1. |
| **Personalizado** | Mantiene el nivel de zoom elegido mientras se visualiza. |

El ajuste «Zoom al navegar» controla si al cambiar de imagen se vuelve a la vista Ajustar o 1:1 seleccionada, o se conserva el zoom actual.

### Desplazamiento

- Haz clic y arrastra para mover una imagen mayor que el área del visor.
- En dispositivos táctiles puedes arrastrar con un dedo y pellizcar con dos.
- El zoom mantiene fijo el punto situado bajo el puntero mientras la imagen escala.

---

## Pantalla completa

### Entrar en pantalla completa

- Pulsa `Intro` o `G`.
- Pulsa `Ctrl+F`.
- Usa el botón de pantalla completa de la barra o el menú Vista.
- Configura la acción del doble clic como Pantalla completa en Configuración.
- Una presentación puede entrar en pantalla completa automáticamente al iniciarse.

### Funciones en pantalla completa

| Función | Descripción |
|---|---|
| **Interfaz fantasma** | Los controles se desvanecen tras un periodo de inactividad. |
| **Vista inmersiva** | Oculta el marco normal de la ventana. |
| **Movimiento del ratón** | Devuelve temporalmente los controles disponibles. |
| **Cartel del nombre de archivo** | Muestra el nombre actual cuando está activado en Configuración. |
| **Escape** | Cierra las capas superpuestas o sale de pantalla completa si no hay ninguna activa. |

---

## GIF animados

### Reproducción

- Los GIF se animan en el visor principal cuando la reproducción animada está activada.
- La miniatura activa o bajo el puntero puede animarse en la barra lateral.
- Desactiva **GIF animados** en Configuración para mostrar un fotograma estático en su lugar.
- Usa los controles de navegación habituales para moverte entre archivos GIF.

### Ajustes

| Ajuste | Descripción |
|---|---|
| **GIF animados** | Activa o desactiva la animación en el visor y la barra lateral. |
| **Fondo de transparencia** | Elige el fondo que se muestra tras los píxeles transparentes de la imagen. |

---

## Reproducción de video

Abre videos locales en pestañas multimedia ligeras junto a las imágenes:

| Formato | Extensiones |
|---|---|
| **MP4 / M4V** | `.mp4`, `.m4v` |
| **WebM** | `.webm` |
| **MOV** | `.mov` |
| **Matroska** | `.mkv` |

La compatibilidad depende de los códecs de video y audio dentro de cada archivo y de los decodificadores del equipo.

- Abre videos desde el selector de archivos, arrastrando y soltando, navegando por carpetas o desde las pestañas.
- Reproduce y pausa con `Espacio`, salta 5 segundos con `←` / `→` y silencia con `M`. `↑` / `↓` siguen navegando entre archivos.
- Los controles compactos se sitúan sobre el video y se ocultan tras un periodo de inactividad. El menú `...` ofrece loop, propiedades, abrir e información de audio.
- Los videos se reproducen automáticamente al abrirlos por defecto; desactiva **Reproducción automática al abrir** en el menú `...` para la reproducción manual. La preferencia se guarda.
- Usa el botón de pantalla completa o `Ctrl+F` para la pantalla completa nativa con el fotograma completo ajustado a la pantalla. `Escape` vuelve a la ventana.
- Solo hay un reproductor activo, lo que mantiene ligeras las pestañas inactivas. La posición de reproducción sobrevive al cambio de pestaña y se reinicia cuando la restauración de sesión está activada.
- Las miniaturas de video son fotogramas estáticos. La edición de imagen, la copia de imagen, el fondo de pantalla y las acciones de imprimir o exportar están desactivadas para videos, y las presentaciones muestran solo imágenes.
- Los códecs no compatibles muestran un error. HEVC y el audio multicanal no tienen compatibilidad universal; no se incluye transcodificador ni dependencia de reproductores externos.

### Referencia de compatibilidad de códecs

Las siguientes combinaciones están cubiertas por las pruebas locales de reproducción de CyberViewer. Muestran muestras probadas, no una garantía completa de decodificación para cualquier archivo con la misma extensión.

| Multimedia | Contenedor / extensión | Combinación cubierta por las pruebas de reproducción |
|---|---|---|
| Video | MP4, M4V, MOV, MKV | Video H.264/AVC con audio AAC-LC; probado desde MP4 y remezclado en los otros contenedores |
| Video | WebM | Video VP9 con audio Opus |
| Audio | MP3 | MPEG-1 Layer III, 128 kb/s |
| Audio | WAV | PCM de 16 bits, 44,1 kHz, mono |
| Audio | FLAC | FLAC de 16 bits, 16 kHz |
| Audio | OGG, OGA, OPUS | Ogg Vorbis a 16 kHz; Ogg Opus, codificación de voz mono |
| Audio | AAC, M4A | AAC-LC en ADTS (`.aac`) y MP4 (`.m4a`) |

Los archivos que usan estos contenedores pueden diferir en perfil de códec, tasa de bits, frecuencia de muestreo, disposición de canales y decodificadores disponibles de Electron/Windows. HEVC y el audio multicanal no tienen compatibilidad universal. CyberViewer no transcodifica multimedia.

---

## Reproducción en YouTube

Elige **Abrir enlace de YouTube** en el menú principal o pulsa `Ctrl+L` para pegar el enlace de un video, Short, directo o playlist pública. Los enlaces que contienen un video y una playlist conservan ese contexto; se admiten marcas de tiempo e índices de playlist.

- El reproductor oficial de YouTube ofrece reproducción, volumen, subtítulos, calidad y su selector de playlist.
- Los controles del pie añaden Anterior y Siguiente, repetición de playlist, reintento y abrir el video actual en YouTube. La acción externa conserva la playlist y la posición actuales; usa el manejador de la aplicación de YouTube del sistema cuando está configurado o el navegador predeterminado en caso contrario.
- Elige **Abrir archivo local...** en el pie o pulsa `Ctrl+O` para usar el selector de archivos estándar. Abre contenido multimedia que ya tengas localmente; CyberViewer no descarga videos de YouTube ni extrae sus streams.
- Usa el botón de pantalla completa de YouTube o la pantalla completa de CyberViewer (`Ctrl+F`). `Escape` sale de la pantalla completa de la aplicación o pasa a la pantalla completa nativa de YouTube. CyberViewer no inyecta scripts ni muestra overlays sobre el reproductor.
- No sueltes archivos sobre el reproductor de YouTube. Suelta contenido local sobre la barra de pestañas para insertarlo allí o usa el selector de archivos.
- **Reproducción automática al abrir** en el diálogo de enlace comparte la preferencia guardada para video local.
- Solo hay un reproductor en línea activo a la vez; cambiar de pestaña o suspender la aplicación lo libera. La restauración opcional de sesión conserva el elemento actual y la posición de reproducción.
- Se necesita conexión a internet y permiso para insertar el video. Los elementos privados, con restricción de edad, eliminados, bloqueados por región o con inserción desactivada pueden no estar disponibles. Los errores ofrecen reintentar o abrir en YouTube.
- El contenido remoto se ejecuta en un sandbox independiente sin acceso a las APIs de archivos ni de configuración de CyberViewer. YouTube controla su stream, las recomendaciones, la publicidad y el tratamiento de datos según sus [políticas para servicios de API](https://developers.google.com/youtube/terms/developer-policies) y sus [requisitos de funcionalidad mínima](https://developers.google.com/youtube/terms/required-minimum-functionality).

---

## Varios monitores

### Selección de pantalla

- Usa el selector de monitor de Configuración para elegir una pantalla o conservar el último monitor usado.
- La pantalla elegida se recuerda para el siguiente inicio.
- La colocación en pantalla completa y en ventana normal es consciente de DPI en equipos Windows con escalados mixtos.

### Gestión de ventanas

- Los límites de la ventana se ajustan al área de trabajo de la pantalla seleccionada.
- Los tamaños guardados inflados por DPI se corrigen automáticamente.
- La posición y el tamaño normales de la ventana se recuerdan por pantalla.
- Pasa el cursor sobre el nombre de la barra de título para ver la ruta completa, incluso si la ventana no está enfocada.

---

## Historial reciente

### Elementos y carpetas recientes

CyberViewer conserva hasta 10 elementos recientes (imágenes y medios locales, además de videos y playlists de YouTube reproducidos correctamente) y 10 rutas de carpetas recientes:

- Accede desde Archivo > Recientes o Archivo > Carpetas recientes.
- La bandeja del sistema puede mostrar la misma lista de imágenes recientes.
- La pantalla de bienvenida puede mostrar la lista de recientes en su panel lateral colapsable, con un icono o miniatura para cada entrada y el título real de las playlists de YouTube. El mismo panel tiene una lista **Cerradas** con las pestañas cerradas hace poco, ambas listas se limpian por separado y el panel se puede ocultar desde Configuración.
- Las vistas previas recientes tienen su propia carpeta de caché, depurada cuando las entradas salen de la lista y borrada con la caché de miniaturas.
- Borra el historial reciente, el de carpetas o el de la bandeja desde el menú correspondiente o desde Configuración.
- Los archivos y carpetas que ya no existen se eliminan cuando CyberViewer detecta que no están disponibles.

### Favoritos

Marca imágenes como favoritas para acceder rápido a ellas:

- Usa `F`, el menú Favoritos, el menú contextual de una pestaña o el menú contextual de una miniatura.
- Usa el menú Favoritos para añadir, quitar o ver favoritos.
- Usa el interruptor de estrella de la barra de título o el menú Favoritos para abrir la vista de Favoritos; al salir vuelves a la imagen de la carpeta que estaba activa antes de entrar.
