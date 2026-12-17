[English](FAQ) · **Español**

# Preguntas frecuentes

Respuestas a las preguntas habituales sobre CyberViewer, su configuración y su uso diario.

---

## General

### ¿Qué es CyberViewer?

CyberViewer es un visor para Windows de imágenes, video y audio locales, y videos o playlists de YouTube: recorre carpetas con miniaturas, amplía y desplaza, hace ediciones ligeras, reproduce multimedia en pestañas dedicadas y muestra fotos como presentación.

### ¿CyberViewer es gratuito?

Sí. CyberViewer es software libre y de código abierto bajo la Licencia Pública General GNU v3.0 solo (identificador SPDX: GPL-3.0-only). Consulta la [sección de donaciones](https://github.com/CyberGems/CyberViewer#-donate) si quieres apoyar el proyecto.

### ¿Qué formatos de imagen admite?

CyberViewer admite JPG, JPEG, PNG, GIF, WebP, BMP, TIFF, TIF, ICO y AVIF.

### ¿Puedo reproducir videos o música?

Sí. El video local (MP4, M4V, WebM, MOV, MKV) y el audio (MP3, WAV, FLAC, Ogg, OGA, Opus, AAC, M4A) se reproducen en pestañas multimedia con los mismos controles, y los videos o playlists de YouTube se abren desde **Archivo > Abrir enlace de YouTube** (`Ctrl+L`). Consulta [Reproducir videos](Viewing-es#reproducir-videos) y [Reproducir audio](Viewing-es#reproducir-audio) en [Visualización](Viewing-es).

### ¿Puedo usar CyberViewer como visor de imágenes predeterminado?

El instalador de Windows registra CyberViewer para las extensiones de imagen compatibles. Puede que Windows te pida elegirlo en **Configuración > Aplicaciones > Aplicaciones predeterminadas**. Las versiones portables pueden requerir la asociación manual.

---

## Visualización

### ¿Cómo recorro una carpeta de imágenes?

Abre una imagen o una carpeta y usa la barra lateral de miniaturas o las flechas para navegar. La barra lateral se puede mostrar desde la barra de acciones o configurarse para que se abra con la app.

### ¿Puedo ver GIF animados?

Sí. La reproducción de GIF está activada por defecto en el visor y en la barra lateral de miniaturas. Para congelarlos, desactiva **Configuración > Interfaz > GIF animados**.

### ¿Cómo hago zoom?

- Usa la rueda del ratón sobre el visor.
- Pulsa `+` o `=` para ampliar y `-` para reducir.
- Pulsa `B` o `0` para ajustar la imagen a la ventana.
- Pulsa `A` para el tamaño original (1:1).
- Usa la acción configurada para el doble clic, que puede alternar el zoom, ajustar, mostrar la vista original, entrar en pantalla completa o no hacer nada.

### ¿Cómo entro en pantalla completa?

Pulsa `Intro` o `G`, haz clic en el botón de pantalla completa o usa el menú **Vista**. Pulsa `Escape` para salir de pantalla completa cuando no haya activa una acción de mayor prioridad, como un modal o una presentación.

### ¿Por qué está vacía la barra lateral?

La barra lateral se rellena cuando CyberViewer tiene la ruta de una imagen dentro de una carpeta. Abre una carpeta o muestra la barra lateral con su tirador del borde. La generación de miniaturas se ejecuta en segundo plano y se puede pausar ocultando la barra lateral.

---

## Edición

### ¿Puedo rotar imágenes?

Sí. Pulsa `Q` para rotar a la izquierda o `E` para rotar a la derecha. Por defecto, la rotación se previsualiza primero: usa **Guardar** o `Intro` para aplicarla, o **Descartar** y `Escape` para cancelarla. Activa **Configuración > Interfaz > Guardar rotaciones automáticamente** para guardar cada giro de inmediato.

La exportación PNG conserva los píxeles decodificados y la transparencia sin redimensionar ni aplicar otra pasada con pérdida, pero puede descartar metadatos, animación, datos HDR y perfiles avanzados de color. Consulta [Edición](Editing-es#calidad-de-imagen-y-metadatos).

### ¿Puedo recortar imágenes?

Sí. Abre **Recortar** o pulsa `C`, ajusta el marco y elige **Aplicar**. El modo recorte empieza desde la orientación original y crea una copia `_cropped` por defecto.

### ¿Puedo redimensionar imágenes?

Sí. Abre **Redimensionar** o pulsa `R`, introduce las dimensiones o elige un preset, selecciona el algoritmo de remuestreo y aplica el resultado. Por defecto se crea una copia.

### ¿Puedo ajustar los colores?

Sí. Abre **Ajustar** o pulsa `J` para cambiar brillo, contraste, saturación, desenfoque, escala de grises e invertir. El panel incluye una vista previa en vivo y una comparación momentánea A/B. Por defecto se crea una copia.

### ¿Las ediciones son destructivas?

Recortar, redimensionar y ajustar colores crean archivos nuevos por defecto. Desactivar **Aplicar a una copia** permite explícitamente que esas herramientas sobrescriban el origen. La rotación queda pendiente hasta guardarla, o sobrescribe el archivo actual de inmediato cuando el autoguardado está activo. Los volteos siempre crean una copia y conservan el original.

---

## Presentación

### ¿Cómo inicio una presentación?

Pulsa `S`, haz clic en el botón de presentación o elige **Vista > Presentación > Iniciar presentación**. La reproducción empieza de inmediato y usa la lista de imágenes de la carpeta actual.

### ¿Puedo configurar el intervalo?

Sí. Elige 2, 3, 5 o 10 segundos desde la barra de presentación o en **Configuración > Presentación**. El intervalo elegido se guarda para sesiones posteriores.

### ¿Puede repetirse la presentación?

Sí. El modo loop está activado por defecto. Desactívalo desde la barra de presentación, el menú **Vista > Presentación** o **Configuración > Presentación** para pausar al llegar al final.

### ¿La presentación empieza en pantalla completa?

Sí, por defecto. Desactiva **Pantalla completa al iniciar** en **Configuración > Presentación** para mantenerla en la ventana normal de la aplicación.

---

## Operaciones con archivos

### ¿Puedo guardar una copia en otro formato?

Sí. Usa **Archivo > Guardar Como** o `Ctrl+S`. El diálogo ofrece PNG, JPEG y una opción de todos los archivos.

### ¿Puedo exportar una imagen a PDF?

Sí. Usa **Archivo > Exportar PDF** o `Ctrl+P` para abrir el panel compartido de impresión y exportación. Elige Ajustar a imagen, Carta, A4, Legal o A3 y luego selecciona orientación y márgenes cuando corresponda.

### ¿Puedo imprimir imágenes?

Sí. Usa **Archivo > Imprimir**, el botón de impresora de la barra o `Ctrl+P`. La imagen se envía al diálogo de impresión del sistema con las opciones de página seleccionadas.

### ¿Puedo copiar imágenes al portapapeles?

Sí. `Ctrl+C` copia la vista actual como datos PNG. `Ctrl+V` carga una imagen desde el portapapeles.

### ¿Cómo elimino una imagen?

Pulsa `Delete`, haz clic en el botón de la papelera o elige **Mover a papelera** en el menú contextual. CyberViewer pide confirmación antes de mover un archivo del disco a la Papelera de reciclaje de Windows.

### ¿Puedo poner una imagen de fondo de pantalla?

Sí. Usa **Archivo > Establecer como fondo de pantalla** y elige Rellenar, Ajustar, Centrar o Extender.

---

## Solución de problemas

### Windows muestra un aviso de SmartScreen al instalar
Puede ocurrir con una versión nueva sin firma mientras Windows consolida la reputación del instalador. Consulta [Instalación y configuración](Installation-and-Setup-es#windows-smartscreen) para ver los pasos y continuar.

### Las imágenes se abren despacio

CyberViewer transmite las imágenes locales mediante su protocolo propio, pero los archivos muy grandes siguen necesitando tiempo para decodificarse. Las miniaturas de carpeta se generan por separado en una cola en segundo plano.

### Las miniaturas no cargan

Comprueba que la barra lateral esté visible y que la carpeta contenga archivos de imagen compatibles. La generación de miniaturas prioriza la imagen activa. Puedes limpiar la caché desde **Configuración > Respaldo y datos** y dejar que se reconstruya.

### El atajo global no funciona

Abre **Configuración > Sistema** y comprueba el atajo configurado. Es posible que otra aplicación ya tenga esa combinación. Elige otra distinta o haz clic en el campo y usa **Retroceso** o **Delete** para limpiarlo.

### CyberViewer no inicia

En una instalación, inténtalo de nuevo después de cerrar cualquier proceso residual y consulta el Visor de eventos de Windows si el problema continúa. Si lo ejecutas desde el código fuente, instala las dependencias con `npm install` antes de usar `npm start`.

### Las asociaciones de archivos no funcionan

Vuelve a ejecutar el instalador o elige CyberViewer manualmente en **Configuración de Windows > Aplicaciones > Aplicaciones predeterminadas**. Para la entrada de vista previa del menú contextual del Explorador, activa **Configuración > Sistema > Menú contextual**.

---

## Contribuir

### ¿Cómo reporto un error?

Abre un incidente en [GitHub Issues](https://github.com/CyberGems/CyberViewer/issues) con la versión de CyberViewer, la versión de Windows, los pasos para reproducirlo y el comportamiento esperado frente al observado.

### ¿Cómo contribuyo código?

Haz un fork del repositorio, crea una rama enfocada, implementa el cambio y envía un pull request con una descripción clara.

### ¿Cómo ayudo con las traducciones?

Las cadenas de la interfaz viven en `i18n/locales/`, un archivo JSON por idioma (inglés, español, alemán, francés, italiano y portugués). Cuando cambies texto visible para el usuario, actualiza todos los idiomas incluidos y ejecuta `npm run i18n:check`, que falla ante claves ausentes o desalineadas.

### ¿Cómo puedo donar?

Consulta la [sección de donaciones](https://github.com/CyberGems/CyberViewer#-donate) del README principal.
