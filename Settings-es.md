[English](Settings) · **Español**

# Configuración

CyberViewer agrupa sus preferencias en seis pestañas de configuración. Los cambios se aplican y se guardan automáticamente mientras la ventana de configuración está abierta. Pulsa `Escape` o elige **Cerrar** cuando termines.

Abre la configuración desde el botón de engranaje de la barra de título o pulsa `Ctrl+,`.

---

## Buscar ajustes

El campo de búsqueda está fijo en la parte superior de la barra lateral de configuración y filtra las seis pestañas a la vez sin dejar de permitir editar los controles coincidentes. Los resultados se agrupan bajo la pestaña y la sección a las que pertenecen, y un recuento en vivo indica cuántos ajustes coinciden.

![Búsqueda de ajustes filtrando todas las pestañas con resultados agrupados por pestaña y sección](images/wiki-settings-search-es.png)

*Búsqueda en todas las pestañas desde el campo fijo de la barra lateral; los controles coincidentes siguen siendo editables y los resultados conservan las cabeceras de pestaña y sección.*

- Escribe para filtrar en el sitio; se buscan etiquetas, descripciones, nombres de sección, nombres de pestaña y etiquetas de opciones, nunca valores actuales, rutas ni datos guardados.
- `Ctrl+F` enfoca y selecciona el campo de búsqueda mientras la configuración está abierta.
- `Escape` borra primero una consulta no vacía; con la consulta vacía cierra la configuración como siempre.
- El botón de borrar o vaciar el campo restablece la pestaña y la posición de desplazamiento anteriores.

---

## General

| Ajuste | Descripción |
|---|---|
| **Idioma** | Elige inglés, español, alemán, francés, italiano o portugués para la interfaz, o Automático para seguir el idioma de Windows. Se usa inglés cuando el idioma del sistema no está incluido. |
| **Monitor de apertura** | Usa el último monitor o fuerza una pantalla conectada concreta al abrir la app. |
| **Restaurar sesión anterior** | Recupera las pestañas anteriores (incluida una de bienvenida), las vistas y las rotaciones pendientes al iniciar CyberViewer. Consulta [Visualización](Viewing-es). |
| **Recordar el estado de reproducción entre pestañas** | Activado por defecto. Un video, una pista de audio o un elemento de YouTube en reproducción continúa al volver a su pestaña; uno pausado sigue pausado. Con esta opción desactivada, al volver a una pestaña el medio siempre queda pausado. |
| **Al soltar archivos en el visor** | Decide si soltar en el centro abre nuevas pestañas (predeterminado) o reemplaza la pestaña actual. Soltar sobre la barra de pestañas siempre abre en la posición donde se suelta. |

---

## Apariencia

### Tema

| Tema | Descripción |
|---|---|
| **CyberViewer** | Interfaz oscura con acento de color (predeterminado) |
| **Gris** | Escala de grises sobria que conserva el tinte de acento elegido; Plata le da un aspecto monocromático |
| **Claro** | Interfaz clara con acento de color |

![Ajustes de apariencia con el tema Claro y el acento Cian](images/wiki-settings-light-es.png)

*Tema Claro con el acento Cian en Configuración > Apariencia.*

### Color de acento

Elige el acento usado en toda la interfaz. Cada círculo muestra su nombre en un tooltip, y las selecciones antiguas Naranja, Menta y los tonos previos de Fucsia y Rojo pasan a los actuales:

| Color | Hex |
|---|---|
| **Cian** | `#00d4ff` |
| **Azul** | `#4d8dff` |
| **Violeta** | `#b967ff` |
| **Fucsia** | `#e467a6` |
| **Rosa** | `#ffadbb` |
| **Rojo** | `#ff5757` |
| **Coral** | `#d67c5c` |
| **Ámbar** | `#ffae00` |
| **Verde** | `#a8ff3e` |
| **Plata** | `#c9c9c9` |

![Ajustes de apariencia con el tema Gris y el acento Plata](images/wiki-appearance-gray-silver-es.png)

*Tema Gris con el acento Plata en Configuración > Apariencia.*

### Fondo de transparencia

Elige cómo se muestran los píxeles transparentes:

| Estilo | Descripción |
|---|---|
| **Automático (según tema)** (predeterminado) | Sigue el tema actual: cuadriculado oscuro para los temas CyberViewer y Gris, cuadriculado claro para el tema Claro. |
| **Cuadriculado oscuro** | Cuadriculado oscuro tras los píxeles transparentes. |
| **Cuadriculado claro** | Cuadriculado claro tras los píxeles transparentes. |
| **Sin cuadriculado** | Fondo sólido sin cuadrícula. |

Las instalaciones actualizadas desde versiones anteriores conservan su elección guardada; el estilo Automático que sigue al tema solo es el punto de partida para instalaciones nuevas y migradas.

### Delineado de imagen

Activa un delineado sutil alrededor de la imagen mostrada en el visor.

### Opacidad del fondo de los modales

Ajusta el oscurecimiento detrás de los diálogos entre el 40 % y el 95 %; el valor predeterminado es el 84 %. Los fondos de Ajustes, Acerca de y las confirmaciones sobre video siguen siendo proporcionalmente más claros. La elección se aplica a los tres temas.

---

## Interfaz

| Ajuste | Descripción |
|---|---|
| **Panel Lateral** | Muestra el panel de miniaturas al iniciar la app. Desactivado por defecto. |
| **Mantener el estado del panel por pestaña** | Activado por defecto. Cada pestaña recuerda si el panel está abierto o cerrado, evitando escaneos innecesarios. |
| **Orden de archivos en la carpeta** | Ordena los archivos de una carpeta por nombre, fecha de modificación, fecha de creación, tamaño o tipo. El selector al pie de la barra lateral lo cambia al vuelo. |
| **Orden descendente** | Invierte el orden de la carpeta: de Z a A, del más reciente al más antiguo o del archivo más grande al primero. |
| **Tarjetas compactas en la barra lateral** | Oculta la franja del nombre para que quepan más archivos; al pasar el cursor aparece el nombre completo. |
| **Panel de recientes en Inicio** | Muestra la lista colapsable de archivos recientes y pestañas cerradas junto a la tarjeta de bienvenida. Activado por defecto. |
| **Barra de Estado** | Muestra dimensiones de la imagen, tamaño de archivo, zoom y estado del escaneo de miniaturas. Activada por defecto. |
| **Iconos de tipo en las pestañas** | Identifica imágenes, videos, audio y YouTube en la barra de pestañas y en el selector. Activado por defecto. |
| **Abrir pestañas nuevas junto a la actual** | Coloca una pestaña nueva al lado de la activa. Activado por defecto. |
| **Cancelar ediciones sin confirmar al cambiar de pestaña** | Descarta un recorte, redimensionado o rotación pendiente al dejar la pestaña. Activado por defecto. |
| **GIF animados** | Reproduce GIF animados en el visor y en el panel lateral. |
| **Guardar rotaciones automáticamente** | Guarda cada giro de 90° de inmediato en lugar de mostrar los controles pendientes Guardar y Descartar. Desactivado por defecto. La exportación PNG puede descartar metadatos, animación, datos HDR y perfiles avanzados de color; consulta [Edición](Editing-es#calidad-de-imagen-y-metadatos). |
| **Mostrar nombre en pantalla completa** | Muestra el nombre del archivo actual sobre la imagen en pantalla completa. |
| **Ocultar nombre en pantalla completa automáticamente** | Oculta el nombre de archivo tras un periodo de inactividad. |
| **Ocultar botones de navegación** | Oculta los botones laterales de navegación tras un periodo de inactividad sobre el visor. |
| **Retraso de ocultación** | Ajusta el retraso de inactividad entre 0,5 y 10 segundos (2 segundos por defecto). |
| **Botón de atajos** | Muestra u oculta la guía rápida de atajos en la barra de título. |
| **Desactivar tooltips** | Oculta los tooltips de la interfaz. |
| **Acción del doble clic** | Elige pantalla completa, alternar zoom, ajustar a ventana, tamaño real o ninguna acción. |
| **Zoom al navegar** | Vuelve a la vista Ajustar o 1:1 seleccionada, o conserva el zoom actual al cambiar de imagen. |

---

## Presentación

| Ajuste | Descripción |
|---|---|
| **Intervalo** | Tiempo entre imágenes: 2, 3, 5 o 10 segundos. |
| **Repetir carpeta (loop)** | Vuelve a la primera imagen al llegar al final. Activado por defecto. |
| **Pantalla completa al iniciar** | Entra en pantalla completa inmersiva al comenzar una presentación. Activado por defecto. |

Consulta [Presentación](Slideshow-es) para los controles de reproducción y los atajos de teclado.

---

## Sistema

| Ajuste | Descripción |
|---|---|
| **Cerrar a la bandeja** | Mantiene CyberViewer en ejecución en el área de notificaciones al cerrar la ventana. |
| **Descargar imágenes al ocultar** | Descarga la imagen actual al ocultar en la bandeja. Sigue disponible en Imágenes recientes. |
| **Imágenes recientes en bandeja** | Muestra la lista de imágenes recientes en el menú de la bandeja. También se puede borrar desde aquí. |
| **Sugerencias de CyberGems** | Muestra otras apps de la suite CyberGems en el menú de la bandeja y en el diálogo Acerca de. |
| **Inicio automático** | Inicia CyberViewer con Windows, minimizado. |
| **Menú contextual** | Añade CyberViewer al menú contextual del Explorador de Windows para imágenes compatibles. |
| **Múltiples instancias** | Permite más de una ventana de CyberViewer. Se aplica tras el siguiente inicio. |
| **Atajo de alternar** | Define el atajo global para mostrar u ocultar CyberViewer. El predeterminado es `Alt+Shift+V`. |

La integración con el menú contextual se gestiona por usuario. Las ventanas de instancias múltiples abiertas directamente con un archivo son independientes del lanzamiento residente desde la bandeja.

La fila **Atajo de alternar** incluye dos botones con icono: el borrador limpia el atajo (sin atajo global) y la flecha de rotación restaura el predeterminado `Alt+Shift+V`. Ambos guardan de inmediato.

### Asociaciones de archivos

El panel **Asociaciones de archivos** muestra el visor actual de cada formato compatible de imagen, video y audio, leyendo el registro de Windows en vivo. Los formatos donde CyberViewer es el visor predeterminado aparecen resaltados.

- El panel es de solo lectura; Windows gestiona la elección real.
- Los botones de abajo abren la configuración de aplicaciones predeterminadas de Windows o actualizan el estado.
- El instalador ofrece casillas independientes de visor predeterminado para imágenes, videos y audio.

La primera vez que cierras la ventana con **Cerrar a la bandeja** desactivado, CyberViewer pregunta qué hacer: **Minimizar a la bandeja** mantiene la app en segundo plano para que las imágenes abran antes y **Salir** la cierra por completo. Marcar **Recordar mi elección** guarda la respuesta para que los cierres futuros la sigan sin preguntar; si no, la pregunta vuelve a aparecer en el siguiente cierre.

---

## Respaldo y datos

### Exportar e importar

La exportación e importación manual, y las copias programadas, están documentadas en [Copias de seguridad](Backup-es).

### Datos y diagnóstico

| Acción | Resultado |
|---|---|
| **Abrir carpeta de datos** | Abre la carpeta local donde CyberViewer guarda la configuración, la caché de miniaturas y la caché de vistas previas de Recientes. |
| **Limpiar caché de miniaturas** | Elimina las miniaturas generadas, incluidas las vistas previas de Recientes. Se vuelven a crear cuando hacen falta. |
| **Limpiar historial reciente** | Borra archivos, enlaces y carpetas recientes sin cambiar favoritos ni archivos reales. |

### Restablecer ajustes de fábrica

**Restablecer** devuelve las preferencias de la aplicación a sus valores predeterminados. Se conservan los favoritos y la lista de recientes. Confirma la acción en el diálogo antes de continuar.

---

## Actualizaciones

**Avisos de actualización** está en la pestaña Sistema. Controla si CyberViewer busca una versión nueva al arrancar y muestra el aviso de actualización por sí solo.

Cuando hay una actualización disponible, aparece un botón en la barra de título que abre la tarjeta de actualización. La tarjeta lista las notas de la versión en tu idioma y ofrece **Actualizar ahora**, **Descargar en segundo plano**, **Omitir versión** y **Más tarde**, según la etapa.

Una comprobación manual desde **Ayuda > Buscar actualizaciones** o **Acerca de > Buscar actualizaciones** siempre informa su resultado, incluso con los avisos desactivados.
