[English](MP3-Tag-Editor) · **Español**

# Editor de etiquetas MP3

CyberViewer incluye un editor de etiquetas ID3v1 e ID3v2 integrado directamente en el modal **Propiedades** para archivos `.mp3` locales.

Puedes consultar los datos técnicos del archivo, editar metadatos y letras de canciones, cambiar o exportar la carátula y analizar la sonoridad o el tempo sin abrir otra herramienta.

---

## Abrir el editor de etiquetas

Abre **Propiedades** mientras reproduces o inspeccionas un archivo `.mp3` local:

- Pulsa `P` desde cualquier parte del visor.
- Haz clic en el botón **Propiedades** de la barra de herramientas del visor.
- Haz clic derecho sobre el lienzo de audio y elige **Propiedades**.
- Haz clic directamente en la carátula, el título de la pista o el subtítulo de artista/álbum sobre el lienzo de audio.

Las pestañas de etiquetas y las herramientas de carátula aparecen automáticamente en archivos `.mp3` locales, mientras que el resto de imágenes, videos, audios o elementos de YouTube muestran la vista estándar de solo lectura. También puedes copiar el nombre del archivo o la ruta completa desde la pestaña **Básico**.

---

## Pestañas disponibles

| Pestaña | Contenido |
|---|---|
| **Básico** | Metadatos del archivo (nombre, ruta, fechas, posición en carpeta, detalles técnicos de audio) y vista previa de la carátula con sus acciones de edición. |
| **Letra** | Editor dedicado para letras no sincronizadas incrustadas (marco `USLT` dentro de ID3v2). |
| **ID3v1** | Campos clásicos de 30 caracteres ID3v1 / ID3v1.1 (`Título`, `Artista`, `Álbum`, `Año`, `Comentario`, lista estándar de `Género` y `N.º pista` numérico). |
| **ID3v2** | Metadatos Unicode completos (`Título`, `Artista`, `Álbum`, `Artista del álbum`, `N.º pista`, `N.º disco`, `Género`, `Año`, `Comentario`, `URL`, `Copyright`, `Editorial`, `Compositor`, `Director`, `Codificado por`, `Estado de ánimo`, `Catálogo`, `ISRC`, `Valoración`, `Tonalidad`, `Ganancia pista`, `Ganancia álbum`, `BPM` y `Parte de compilación`). |

Las pestañas que ya tienen etiquetas en disco muestran un punto indicador discreto. Dentro de **ID3v2**, haz clic en **Campos desconocidos...** para revisar y marcar para borrado marcos adicionales no estándar.

![Modal de Propiedades con el editor de etiquetas ID3v2 abierto y metadatos de ejemplo](images/wiki-mp3-tag-editor-es.png)

*Modal de Propiedades con la pestaña ID3v2 abierta y etiquetas rellenas.*

---

## Editar la carátula

En la pestaña **Básico**, usa la barra de acciones bajo la vista previa o interactúa con la imagen para gestionar la carátula incrustada:

- **Cambiar carátula**: Abre un selector para elegir una imagen local JPG, PNG, WebP, GIF o BMP como nueva carátula incrustada.
- **Arrastrar y soltar**: Suelta un archivo de imagen directamente sobre el área de vista previa dentro del modal de Propiedades.
- **Pegar carátula**: Haz clic en **Pegar carátula** o pulsa `Ctrl+V` (cuando ningún campo de texto tiene el foco) para usar una imagen del portapapeles.
- **Guardar carátula como...**: Exporta a disco una copia de la carátula incrustada actual.
- **Quitar carátula**: Limpia la carátula incrustada de la etiqueta MP3.

Los cambios de carátula se ven al instante en la vista previa y solo se escriben en el archivo `.mp3` al pulsar **Guardar** (`Ctrl+S`).

---

## Herramientas de etiquetas y análisis de audio

Tanto **ID3v1** como **ID3v2** incluyen utilidades al pie del panel y botones de análisis en **ID3v2**:

- **Copiar a...**: Copia campos entre **ID3v1** e **ID3v2** (y viceversa) sin volver a escribir, o extrae `N.º pista`, `Artista` y `Título` con **Rellenar desde el nombre**.
- **Mayúsculas**: Normaliza campos de texto con **Tipo oración**, **Tipo Título**, **MAYÚSCULAS**, **minúsculas** o **Limpiar espacios**.
- **Eliminar etiqueta**: Marca esta casilla para quitar por completo la etiqueta ID3v1 o ID3v2 activa al guardar.
- **Calcular ganancia de pista**: Usa el icono de actualización junto a **Ganancia pista (dB)** para calcular la sonoridad ReplayGain mediante el análisis FFmpeg incluido.
- **Detectar BPM**: Usa el icono de actualización junto a **BPM** para estimar el tempo de la pista a partir de su flujo de audio.

---

## Guardado y seguridad de los datos

El guardado es explícito y está pensado para mantener intacto el audio:

- Haz clic en **Guardar** o pulsa `Ctrl+S` para escribir los cambios de forma atómica en el archivo MP3.
- Los marcos de audio MPEG no se recodifican, y los marcos ID3v2 no reconocidos se conservan salvo que los marques en **Campos desconocidos...**.
- Cerrar el modal o pulsar `Esc` con cambios pendientes pide confirmación antes de descartar la edición.
- Al guardar, el lienzo de audio actualiza al instante el título, el subtítulo de artista/álbum, la carátula y los detalles en Propiedades.

---

## Atajos de teclado

| Atajo | Acción |
|---|---|
| `P` | Abrir **Propiedades** y el Editor de etiquetas MP3 de la pista activa. |
| `Ctrl+S` | Guardar los cambios de etiquetas y carátula mientras el editor está abierto. |
| `Ctrl+V` | Pegar una imagen del portapapeles en la carátula de **Básico** (sin estar escribiendo en un campo de texto). |
| `Izquierda` / `Derecha` | Cambiar entre **Básico**, **Letra**, **ID3v1** e **ID3v2** cuando el foco está en la barra de pestañas. |
| `Esc` | Cerrar una capa abierta (**Campos desconocidos...**, lista desplegable o menú), o confirmar antes de descartar cambios sin guardar. |
