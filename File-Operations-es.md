[English](File-Operations) · **Español**

# Operaciones con archivos

CyberViewer resuelve las tareas habituales alrededor de la visualización de imágenes y multimedia: abrir archivos y carpetas, consultar propiedades, guardar copias, usar el portapapeles, mover archivos a la Papelera de reciclaje, imprimir, exportar PDF y abrir la ubicación de un archivo.

---

## Abrir imágenes y carpetas

Usa el menú **Archivo** o los siguientes atajos:

| Acción | Atajo | Resultado |
|---|---|---|
| **Abrir multimedia** | `Ctrl+O` | Elige un archivo compatible de imagen, video o audio. |
| **Abrir carpeta** | `Alt+O` | Elige una carpeta y carga sus imágenes en orden natural. |
| **Mostrar en Carpeta** | `W` | Abre la ubicación de la imagen actual en el Explorador de Windows. |
| **Pegar imagen** | `Ctrl+V` | Carga una imagen desde el portapapeles. |

También puedes arrastrar archivos o carpetas compatibles al visor. El diálogo de apertura recuerda la última carpeta utilizada.

- Soltar en el centro abre nuevos archivos en pestañas por defecto o puede reemplazar la pestaña actual.
- Soltar sobre la barra de pestañas abre los archivos en la posición donde los sueltas.
- Las imágenes, medios locales, enlaces de YouTube y carpetas abiertas recientemente están en **Archivo > Recientes** y **Archivo > Carpetas recientes**. Cada lista conserva hasta 10 entradas y las rutas que ya no existen se eliminan al seleccionarlas.

Consulta [Visualización](Viewing-es) para la lista completa de formatos compatibles y métodos de apertura.

---

## Guardar

### Guardar una rotación

Una rotación empieza como vista previa. Cuando hay una rotación pendiente:

- Usa el botón flotante **Guardar** para escribirla en el archivo actual.
- Activa **Guardar copia** junto a los controles de rotación pendiente para exportar un `_rotated.png` deduplicado; el original permanece intacto.
- Pulsa `Intro` para guardar la rotación pendiente.
- Pulsa `Escape` o usa **Descartar** para recuperar la orientación original.

Al guardar una rotación, la imagen se renderiza a resolución completa. Si la imagen rotada venía del portapapeles y aún no tiene ruta en disco, CyberViewer crea un PNG en la carpeta Imágenes predeterminada antes de guardarla.

Con **Configuración > Interfaz > Guardar rotaciones automáticamente** activado, cada giro omite los controles de vista previa y usa esta misma operación de guardado de inmediato. Consulta [Edición](Editing-es#calidad-de-imagen-y-metadatos) para ver los límites de la exportación PNG.

### Guardar Como

Usa **Archivo > Guardar Como...** o `Ctrl+S` para guardar la imagen actual en un archivo nuevo. El diálogo ofrece PNG, JPEG y una opción de todos los archivos. El nombre por defecto usa el sufijo `_copy` y el archivo original se conserva.

Recortar, redimensionar y ajustar colores también guardan una copia nueva por defecto. Sus opciones y sufijos están documentados en [Edición](Editing-es).

---

## Portapapeles

### Copiar imagen

Usa **Archivo > Copiar imagen**, el botón de copiar de la barra o `Ctrl+C` para poner la imagen actual en el portapapeles como datos PNG. Una rotación pendiente se incluye en la vista copiada.

### Pegar imagen

Usa el comando de primer nivel **Pegar imagen** o `Ctrl+V` para cargar una imagen desde el portapapeles. Cuando el portapapeles no contiene una imagen pero sí un enlace de YouTube, `Ctrl+V` abre el enlace en el visor de YouTube. La imagen pegada inicia una sesión temporal de una sola imagen. Recibe una ruta local cuando se guarda una edición y también se puede exportar o copiar como cualquier otra imagen cargada.

### Copiar nombre y ruta

Los menús contextuales de imágenes, videos locales y audio ofrecen **Copiar nombre del archivo**. Los menús de imágenes con archivo en disco usan **Copiar ruta de la imagen**; los de video y audio usan **Copiar ruta del archivo**.

El panel **Propiedades** también está disponible para imágenes, videos locales, pistas de audio y videos o playlists de YouTube. Muestra los detalles relevantes del archivo o multimedia, un fotograma de video local o la miniatura de YouTube cuando están disponibles, y acciones para copiar la ruta o el enlace de origen y un resumen conciso.

En archivos `.mp3` locales, **Propiedades** abre además el [Editor de etiquetas MP3](MP3-Tag-Editor-es) integrado para editar metadatos ID3v1/ID3v2, letras y carátulas incrustadas sin salir del visor.

---

## Mover a la Papelera de reciclaje

Usa la tecla **Delete**, el botón de la papelera de la barra o el menú contextual de la imagen para mover el archivo actual del disco a la Papelera de reciclaje de Windows. CyberViewer muestra antes un diálogo de confirmación.

La operación se puede deshacer desde la Papelera de reciclaje. Una imagen pegada no tiene archivo en disco que mover, así que eliminarla solo la quita de la sesión temporal.

---

## Mostrar en Carpeta

Usa el botón **MOSTRAR** de la barra o pulsa `W` para abrir el Explorador de Windows en la imagen actual. La acción está disponible para imágenes que tienen una ruta en disco.

---

## Imprimir y exportar a PDF

Elige **Archivo > Imprimir**, **Archivo > Exportar PDF**, el botón de impresora de la barra o `Ctrl+P`. CyberViewer abre una única vista previa compartida donde puedes elegir los ajustes de salida.

### Opciones de página

| Opción | Valores |
|---|---|
| **Tamaño de página** | Ajustar a imagen, Carta, A4, Legal o A3. |
| **Orientación** | Vertical u Horizontal para los tamaños con nombre. |
| **Márgenes** | Valores superior, inferior, izquierdo y derecho en centímetros. |
| **Vista previa** | Una página con la imagen contenida en el área de página seleccionada. |

**Ajustar a imagen** dimensiona la página según la imagen y desactiva la orientación y los márgenes. No divide la imagen en varias páginas.

Usa **Imprimir** para enviar el resultado al diálogo de impresión del sistema. Usa **Guardar PDF** para elegir una ruta de PDF y escribir el archivo directamente.

---

## Establecer como fondo de pantalla de Windows

Desde el menú **Archivo** o el menú contextual de la imagen, elige **Establecer como fondo de pantalla** y selecciona un diseño:

| Diseño | Comportamiento |
|---|---|
| **Rellenar** | Llena el escritorio conservando las proporciones de la imagen. |
| **Ajustar** | Muestra la imagen completa conservando sus proporciones. |
| **Centrar** | Mantiene la imagen a su tamaño nativo y la centra. |
| **Extender** | Usa la imagen a lo ancho del área de fondos de pantalla del escritorio. |

Esta función está disponible para imágenes con archivo en disco en Windows. Las imágenes pegadas o soltadas también se pueden establecer como fondo de pantalla directamente, sin guardarlas antes en disco.

---

## Asociaciones de archivos

El instalador de Windows puede registrar CyberViewer como visor de estas extensiones de imagen, video y audio:

| Formato | Extensiones |
|---|---|
| JPEG | `.jpg`, `.jpeg` |
| PNG | `.png` |
| GIF | `.gif` |
| WebP | `.webp` |
| BMP | `.bmp` |
| TIFF | `.tiff`, `.tif` |
| Icono | `.ico` |
| AVIF | `.avif` |
| Video | `.mp4`, `.m4v`, `.webm`, `.mov`, `.mkv` |
| Audio | `.mp3`, `.wav`, `.flac`, `.ogg`, `.oga`, `.opus`, `.aac`, `.m4a` |

Windows puede pedirte que elijas CyberViewer en **Configuración > Aplicaciones > Aplicaciones predeterminadas** al cambiar el visor predeterminado.

---

## Múltiples instancias

Por defecto, CyberViewer usa una sola instancia de la aplicación. Abrir otra imagen mientras ya está en ejecución reenvía la petición a la ventana existente.

Activa **Configuración > Sistema > Múltiples instancias** para permitir más de una ventana de CyberViewer. El cambio se aplica tras el siguiente inicio. Las ventanas de instancias múltiples abiertas directamente con un archivo son independientes y no usan el comportamiento residente de la bandeja.
