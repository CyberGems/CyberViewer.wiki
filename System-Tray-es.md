[English](System-Tray) · **Español**

# Bandeja del sistema

CyberViewer puede permanecer en el área de notificación para que las imágenes se abran más rápido. Al hacer clic derecho en el icono de la bandeja se abre la tarjeta del tray, un panel anclado con el estilo del suite.

---

## Tarjeta principal

| Elemento | Acción |
|---|---|
| **Cabecera** | Abre **Acerca de CyberViewer**. |
| **Fila de estado** | Indica si CyberViewer está en pantalla o guardado en la bandeja. |
| **Mostrar / Ocultar** | Alterna la ventana principal del visor. Junto al elemento se muestra el atajo. |
| **Abrir archivo...** | Elige imágenes, vídeos o audio con el diálogo de apertura. |
| **Archivos recientes** | Los tres archivos más recientes, con miniatura y la ruta completa en una información emergente. |
| **Ver todos (n)** | Abre un panel con hasta diez archivos recientes. |
| **Limpiar lista reciente** | Vacía la lista de recientes desde el menú. |
| **Configuración** | Abre la configuración de CyberViewer. |
| **Ayuda** | Abre el panel de ayuda. |
| **Más de CyberGems** | Abre el panel del suite. Se oculta cuando **Sugerencias de CyberGems** está desactivado. |
| **Salir** | Cierra CyberViewer por completo. |

---

## Ayuda

El flyout de Ayuda de la bandeja y el flyout de Ayuda del menú de la barra de título comparten el mismo orden del estándar, textos y destinos.

| Elemento | Acción |
|---|---|
| **Atajos de teclado** | Restaura la ventana de CyberViewer y abre la guía de atajos. |
| **Documentación online** | Abre el wiki de CyberViewer. |
| **Preguntas frecuentes** | Abre las FAQ del wiki. |
| **Registro de cambios** | Abre `CHANGELOG.md` en la rama `main` del repositorio. |
| **Reportar un problema** | Abre la página de Issues del repositorio para reportar un problema. |
| **Copiar info de diagnóstico** | Copia al portapapeles el resumen de diagnóstico de app, Electron, Chrome, Node y sistema operativo. |
| **Dar una estrella en GitHub** | Da una estrella al repositorio cuando es posible o abre GitHub para completar la acción. |
| **Sitio web oficial** | Abre cybergems.org. |
| **Donar** | Abre la sección de donaciones del repositorio. |
| **Mantener visible en la bandeja...** | Abre la ventana flotante independiente de guía sobre la bandeja con un acceso directo a la configuración de iconos de la barra de tareas de Windows. |
| **Buscar actualizaciones...** | Busca una versión nueva a petición. |
| **Acerca de CyberViewer...** | Abre el diálogo Acerca de. |

La fila de guía de la bandeja (y sus separadores) se oculta del flyout de Ayuda de la app cuando las acciones de bandeja no aplican.

---

## Comportamiento de la bandeja

- **Cerrar a la bandeja** mantiene CyberViewer en el área de notificación al cerrar la ventana.
- **Cerrar imagen al ocultar en la bandeja** descarga la imagen actual y conserva su ruta en Imágenes recientes.
- **Imágenes recientes en la bandeja** controla la lista de recientes del menú y permite vaciarla.
- La primera vez que cierras la ventana con **Cerrar a la bandeja** desactivado, la app pregunta si minimizar a la bandeja o salir, y puede recordar la respuesta.
- El icono de la bandeja se puede gestionar desde la configuración del área de notificación de Windows si está oculto en la flecha. Un aviso flotante independiente aparece una sola vez de forma automática al terminar la bienvenida y puede reabrirse en cualquier momento desde **Ayuda → Mantener visible en la bandeja...**.

---

## Páginas relacionadas

- [Visualización](Viewing-es) para el flujo de imágenes recientes.
- [Configuración](Settings-es) para las opciones de bandeja y sistema.
- [Operaciones con archivos](File-Operations-es) para instancias múltiples y manejo de archivos.
