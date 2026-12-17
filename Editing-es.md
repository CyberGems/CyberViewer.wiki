[English](Editing) · **Español**

# Edición

CyberViewer incluye herramientas ligeras de edición para rotar, recortar, redimensionar, ajustar colores y voltear. La rotación empieza como vista previa. Recortar, redimensionar y ajustar se renderizan al aplicarlos, con opción de copia disponible en cada herramienta.

---

## Rotar

### Acciones de rotación

| Acción | Atajo | Descripción |
|---|---|---|
| **Rotar izquierda** | `Q` | Rota 90° en sentido antihorario. |
| **Rotar derecha** | `E` | Rota 90° en sentido horario. |

### Flujo de guardado

La rotación se previsualiza sobre la imagen actual y queda pendiente hasta que la guardas o la descartas:

- Usa el botón flotante **Guardar** para escribir la imagen rotada en el archivo actual.
- Activa **Guardar copia** junto a las acciones pendientes para crear un archivo `_rotated.png` deduplicado y abrirlo en una pestaña nueva. El archivo de origen no cambia; este interruptor está desactivado por defecto y no afecta al autoguardado.
- Usa **Archivo > Guardar Como** o `Ctrl+S` para exportar la vista actual a un archivo nuevo.
- Pulsa `Escape` o usa el botón flotante **Descartar** para recuperar la orientación original.
- Abrir otra herramienta de edición cancela una vista previa de rotación sin confirmar, para que la herramienta empiece desde la orientación original.

El guardado renderiza la imagen rotada a resolución completa. Una rotación de 90° o 270° intercambia el ancho y el alto de salida.

![Rotación pendiente con los botones flotantes Guardar y Descartar](images/wiki-editing-rotate-es.png)

*Rotación pendiente con los botones flotantes Guardar y Descartar.*

### Autoguardado opcional

Activa **Configuración > Interfaz > Guardar rotaciones automáticamente** para guardar cada giro de 90° de inmediato, sin los controles pendientes. Este ajuste está desactivado por defecto y se recuerda entre sesiones. Cuando está activo, no hay una vista previa sin confirmar que guardar o descartar.

### Calidad de imagen y metadatos

La exportación de rotación usa PNG con las dimensiones naturales de píxeles de la imagen. No la redimensiona ni aplica otra pasada de compresión con pérdida, y conserva los píxeles decodificados y la transparencia.

- Pueden descartarse metadatos como EXIF, etiquetas de orientación, títulos y fechas.
- Pueden perderse o convertirse la animación, la profundidad de 16 bits, HDR, la información de gama amplia y los perfiles avanzados de color.
- Un guardado normal conserva el nombre actual, pero reescribe el archivo como PNG aunque originalmente usara otro formato. El modo copia crea en su lugar un archivo `_rotated.png` deduplicado.

Conserva una copia original si importan los metadatos, la animación, HDR o la precisión del color. Los mismos límites se aplican al guardado confirmado y al autoguardado.

---

## Deshacer y rehacer

Usa los botones Deshacer y Rehacer junto a los controles de rotación, o los atajos de teclado:

| Acción | Atajo |
|---|---|
| **Deshacer** | `Ctrl+Z` |
| **Rehacer** | `Ctrl+Y` o `Ctrl+Mayús+Z` |

- Cada pestaña tiene un historial independiente. Cambiar de pestaña no mueve ni mezcla sus pasos.
- Los pasos de rotación reutilizan la misma imagen de origen comprimida y solo guardan cambios de orientación, por lo que los giros repetidos no vuelven a comprimir los píxeles.
- Recortar, redimensionar y ajustar colores añaden un estado de píxeles después de guardarse. Un resultado creado como copia se abre en su propia pestaña e inicia un historial separado.
- Deshacer solo cambia lo que muestra el visor. Nunca escribe el archivo automáticamente; usa **Guardar** cuando quieras conservar el estado restaurado.
- Con el autoguardado de rotación activado, Deshacer vuelve a la orientación anterior y la deja pendiente hasta que la guardes o la descartes.
- Una recarga externa limpia borra el historial porque el documento mostrado cambió en el disco. Un cambio externo que entra en conflicto con ediciones pendientes conserva los píxeles y el historial actuales.

### Límites de memoria

- Una pestaña conserva hasta 12 estados. Al alcanzar ese límite, se elimina el paso más antiguo.
- Las imágenes de más de 20 megapíxeles, las instantáneas PNG de más de 24 MiB o los destinos que no caben en el presupuesto de memoria desactivan Deshacer para esa operación y muestran un aviso.
- Las instantáneas comprimidas están limitadas a 64 MiB por pestaña y 128 MiB en todas las pestañas. Un Blob de origen compartido se cuenta una sola vez.
- Cuando se necesita más espacio, se eliminan primero los pasos antiguos. El estado visible actual nunca se descarta para hacer sitio a otra pestaña.
- El límite global es de 96 estados en 32 pestañas. Si un estado nuevo no cabe, la edición se aplica igual sin añadirlo al historial.
- El historial solo existe en memoria. No se guarda en los archivos de sesión ni vuelve después de reiniciar CyberViewer.

---

## Recortar

### Cómo recortar

1. Haz clic en **Recortar** o pulsa `C`.
2. El marco de recorte se abre alrededor de la imagen visible.
3. Arrastra dentro del marco para moverlo o arrastra un tirador para cambiar su tamaño.
4. Haz clic en **Aplicar** o pulsa `Intro` cuando el recorte sea válido.
5. Pulsa `Escape` para cancelar el modo recorte.

![Marco de recorte con los ocho tiradores y las acciones Aplicar y Cancelar](images/wiki-editing-crop-es.png)

*Marco de recorte con los ocho tiradores y las acciones Aplicar y Cancelar.*

### Tiradores del recorte

- Hay ocho tiradores: cuatro esquinas y cuatro bordes.
- El marco no puede salirse de la imagen.
- Los tiradores de esquina conservan la proporción actual del marco.
- Los tiradores de borde permiten cambiar el ancho o el alto por separado.
- La dimensión mínima de recorte es de 50 píxeles de pantalla antes de convertirla a píxeles de salida.

### Opciones de recorte

| Opción | Descripción |
|---|---|
| **Aplicar a una copia** | Guarda un archivo nuevo con el sufijo `_cropped` y conserva la imagen de origen. Activado por defecto. |
| **Aplicar** | Renderiza la región seleccionada y la guarda. Con el modo copia desactivado, se sobrescribe el archivo de origen. |

El modo recorte empieza desde la orientación original de la imagen, así que se descarta una vista previa de rotación sin confirmar al empezar a recortar. Cuando se crea una copia, el resultado se inserta junto a la imagen actual.

---

## Redimensionar

### Cómo redimensionar

1. Haz clic en **Redimensionar** o pulsa `R`.
2. Introduce el ancho y el alto deseados en píxeles o elige un preset.
3. Mantén el bloqueo de proporciones activado o desactívalo para dimensiones independientes.
4. Elige un algoritmo de remuestreo.
5. Decide si el resultado se aplica a una copia y haz clic en **Aplicar**.

### Presets de redimensionado

| Preset | Resultado |
|---|---|
| **1:1 (1080)** | Salida cuadrada de 1080 × 1080 píxeles. |
| **16:9 (720p)** | 1280 × 720 píxeles. |
| **16:9 (1080p)** | 1920 × 1080 píxeles. |
| **25 %** | Reduce ambas dimensiones a la cuarta parte. |
| **50 %** | Reduce ambas dimensiones a la mitad. |
| **200 %** | Duplica ambas dimensiones. |

### Redimensionado manual

El panel de redimensionado ofrece:

- Campos editables de ancho y alto.
- Un bloqueo de proporciones vinculado.
- Un deslizador de escala combinado mientras el bloqueo está activado.
- Deslizadores independientes de ancho y alto cuando el bloqueo está desactivado.
- Un indicador estimado de escala de salida y tamaño de archivo.

### Algoritmos de remuestreo

| Opción | Descripción |
|---|---|
| **Rápido** | Remuestreo por vecino más cercano, de salida nítida y rápida. |
| **Equilibrado** | Remuestreo bilineal, con un resultado más suave. |
| **Alta calidad** | Remuestreo bicúbico, para una salida más suave y detallada. |

### Opciones de redimensionado

| Opción | Descripción |
|---|---|
| **Aplicar a una copia** | Guarda un archivo nuevo y conserva la imagen de origen. Activado por defecto. |
| **Aplicar** | Renderiza las nuevas dimensiones y las guarda. Con el modo copia desactivado, se sobrescribe el archivo de origen. |

---

## Ajustes de color

### Herramientas de ajuste

| Herramienta | Descripción |
|---|---|
| **Brillo** | Aclara u oscurece la imagen. |
| **Contraste** | Aumenta o reduce el contraste. |
| **Saturación** | Ajusta la intensidad del color. |
| **Desenfoque** | Aplica un efecto de desenfoque configurable. |
| **Escala de grises** | Convierte la imagen a escala de grises. |
| **Invertir** | Invierte los colores de la imagen. |

### Vista previa en vivo

1. Haz clic en **Ajustar** o pulsa `J`.
2. Mueve los deslizadores o activa escala de grises e invertir.
3. La vista previa en vivo se actualiza sobre la imagen principal mientras el interruptor de vista previa está activado.
4. Mantén pulsado **A/B** para comparar la imagen original con la vista previa actual.
5. Usa **Restablecer** para devolver todos los controles a sus valores neutros.

El control A/B es momentáneo. El original se muestra mientras mantienes el botón con el ratón, Espacio o Intro, y la vista previa editada vuelve al soltarlo.

![Panel de ajustes con la vista previa en vivo activada](images/wiki-editing-adjust-es.png)

*Panel de ajustes con la vista previa en vivo activada.*

### Flujo de aplicación

| Acción | Resultado |
|---|---|
| **Aplicar a una copia** | Guarda un archivo nuevo con el sufijo `_adjusted` y conserva la imagen de origen. Activado por defecto. |
| **Aplicar** | Renderiza el ajuste a resolución completa. Con el modo copia desactivado, se sobrescribe el archivo de origen. |
| **Cerrar o Escape** | Cierra el panel y descarta la vista previa sin guardar. |

Los ajustes se renderizan mediante un canvas a la resolución completa de la imagen. No modifican el origen hasta que se confirma **Aplicar**.

---

## Voltear

### Acciones de volteo

| Acción | Atajo | Descripción |
|---|---|---|
| **Volteo horizontal** | `H` | Refleja la imagen de izquierda a derecha. |
| **Volteo vertical** | `Shift+H` | Refleja la imagen de arriba abajo. |

Los volteos se guardan de inmediato como un archivo nuevo con el sufijo `_flipped`. La imagen original se conserva y la copia generada se añade después de la imagen actual en la vista de carpeta.

---

## Seguridad al editar

- La rotación se puede descartar mientras su vista previa está pendiente.
- Las herramientas de recorte, redimensionado y ajuste aplican **Aplicar a una copia** por defecto.
- Desactivar el modo copia permite explícitamente sobrescribir el archivo de origen.
- Las copias usan un nombre deduplicado cuando ya existe un archivo con el mismo sufijo.
- Si una imagen venía del portapapeles, CyberViewer le asigna primero una ruta de archivo local antes de guardar una edición.
