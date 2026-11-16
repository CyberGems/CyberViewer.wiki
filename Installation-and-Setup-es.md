[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía cubre la instalación de CyberViewer en Windows, la ejecución desde el código fuente, la gestión de integraciones y cómo mantener la app actualizada.

---

## Requisitos del sistema

| Requisito | Configuración compatible |
|---|---|
| **Sistema operativo** | Windows 10 o Windows 11. |
| **Arquitectura** | x64 de 64 bits. |
| **Runtime instalado** | Ninguno. El instalador y la versión portable incluyen Electron. |

---

## Métodos de instalación

### Instalador de Windows

El instalador es la opción recomendada para el uso habitual:

1. Descarga el último `CyberViewer-Setup-<version>.exe` desde [GitHub Releases](https://github.com/CyberGems/CyberViewer/releases/latest).
2. Ejecuta el instalador.
3. Elige el directorio de instalación y sigue el asistente.
4. En la página de visor predeterminado, selecciona las asociaciones independientes de imagen, video o audio que quieres que registre CyberViewer.
5. Termina la instalación e inicia CyberViewer.

El instalador escribe asociaciones por usuario para los tipos multimedia seleccionados. Puedes cambiar el visor predeterminado después en **Configuración de Windows > Aplicaciones > Aplicaciones predeterminadas**.

El instalador también crea accesos directos en el menú Inicio y el escritorio, admite inglés y español, e incluye tanto la aplicación como su runtime de Electron.

### Versión portable

1. Descarga `CyberViewer-Portable-<version>.exe` desde [GitHub Releases](https://github.com/CyberGems/CyberViewer/releases/latest).
2. Guárdalo en la carpeta donde quieras conservar el ejecutable portable.
3. Ejecútalo directamente. No hace falta ningún asistente de instalación.

La versión portable no aplica automáticamente las asociaciones de archivos del instalador. Usa Aplicaciones predeterminadas de Windows si quieres asociar tipos de imagen, video o audio manualmente.

---

## Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen para un instalador o una versión portable nuevos mientras se consolida su reputación. Es lo esperado en una versión sin firma.

Para continuar con un archivo en el que confías:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

Ejecuta un archivo descargado solo después de comprobar que procede de la página oficial de [GitHub Releases](https://github.com/CyberGems/CyberViewer/releases).

---

## Compilar desde el código fuente

### Prerrequisitos

| Herramienta | Requisito |
|---|---|
| **Windows** | Windows 10 o Windows 11, x64. |
| **Node.js** | Versión LTS actual. |
| **npm** | Incluido con Node.js. |

### Preparación del entorno de desarrollo

```powershell
git clone https://github.com/CyberGems/CyberViewer.git
cd CyberViewer
npm install
npm start
```

### Validación

```powershell
npm test
npm run lint
npm run i18n:sync
```

`npm run i18n:sync` regenera el cargador de localización en tiempo de ejecución después de cambiar `i18n/ui.json`.

### Compilaciones de producción

```powershell
# Compila el instalador NSIS y el ejecutable portable
npm run build

# Compila solo el ejecutable portable
npm run build:portable
```

Los artefactos se escriben en `dist/`:

| Artefacto | Descripción |
|---|---|
| `CyberViewer-Setup-<version>.exe` | Instalador NSIS. |
| `CyberViewer-Portable-<version>.exe` | Ejecutable portable de Windows. |

---

## Inicio automático con Windows

Abre **Configuración > Sistema > Inicio automático** para iniciar CyberViewer con Windows en estado minimizado. El ajuste usa el usuario actual de Windows y también se puede gestionar desde **Configuración de Windows > Aplicaciones > Inicio**.

---

## Actualizaciones automáticas

Las compilaciones NSIS instaladas usan el canal de actualizaciones de GitHub Releases:

1. CyberViewer comprueba si hay una versión nueva al iniciar cuando **Buscar actualizaciones al iniciar** está activado en **Acerca de**.
2. También puedes elegir **Ayuda > Buscar actualizaciones** o usar **Acerca de > Buscar actualizaciones**.
3. Si hay una actualización disponible, elige **Descargar actualización**.
4. Cuando la descarga esté lista, elige **Reiniciar y actualizar**.

Al iniciar la instalación se muestra primero el aviso de cambios sin guardar cuando quedan rotaciones o imágenes pegadas pendientes: cancela para seguir trabajando o descarta para cerrar e instalar. La descarga y la instalación siempre las solicita el usuario. Las versiones portables no pueden actualizarse por sí mismas desde la app, así que descarga un ejecutable portable nuevo desde Releases.

---

## Bandeja del sistema

Activa **Configuración > Sistema > Cerrar a la bandeja** para mantener CyberViewer en ejecución en el área de notificaciones cuando se cierra la ventana principal.

Haz clic derecho en el icono de la bandeja para abrir la tarjeta de la bandeja, una ventana emergente anclada que sigue el estilo de la suite. Ofrece:

| Acción | Resultado |
|---|---|
| **Fila de estado** | Indica si CyberViewer está en pantalla u oculto en la bandeja. |
| **Mostrar / Ocultar** | Alterna la ventana principal del visor, con el atajo mostrado al lado. |
| **Abrir archivo...** | Elige imágenes, videos o audio con el diálogo de apertura. |
| **Archivos recientes** | Abre uno de los cuatro archivos más recientes, ve los diez con miniaturas o borra la lista. |
| **Configuración** | Abre la configuración de CyberViewer. |
| **Ayuda** | Documentación, FAQ, historial de cambios, sitio web, donaciones, Acerca de y controles de actualización. |
| **Más de CyberGems** | Visita en línea las otras apps de la suite. Se oculta si **Sugerencias de CyberGems** está desactivado. |
| **Salir** | Cierra CyberViewer por completo. |

La cabecera de la tarjeta abre **Acerca de CyberViewer** y las entradas de archivos recientes muestran una miniatura con la ruta completa en un tooltip. La opción **Cerrar imagen al ocultar en bandeja** descarga la imagen actual pero conserva su ruta en Imágenes recientes. El icono de la bandeja se puede gestionar desde la configuración del área de notificaciones de Windows si está oculto en el desbordamiento.

---

## Menú contextual del Explorador

Abre **Configuración > Sistema > Menú contextual** para añadir una acción de CyberViewer al menú contextual del Explorador de Windows para archivos de imagen compatibles. La integración se guarda para el usuario actual de Windows y se puede desactivar desde el mismo ajuste.

---

## Asociaciones de archivos

El instalador puede registrar CyberViewer como visor de estas extensiones:

| Formato | Extensiones |
|---|---|
| JPEG | `.jpg`, `.jpeg` |
| PNG | `.png` |
| GIF | `.gif` |
| WebP | `.webp` |
| BMP | `.bmp` |
| TIFF | `.tif`, `.tiff` |
| Icono | `.ico` |
| AVIF | `.avif` |
| Video | `.mp4`, `.m4v`, `.webm`, `.mov`, `.mkv` |
| Audio | `.mp3`, `.wav`, `.flac`, `.ogg`, `.oga`, `.opus`, `.aac`, `.m4a` |

El registro es por usuario. Windows puede requerir una elección explícita en **Configuración > Aplicaciones > Aplicaciones predeterminadas** antes de cambiar el visor predeterminado.

---

## Múltiples instancias

CyberViewer usa una sola instancia de la aplicación por defecto. Las peticiones de apertura de archivos se reenvían a la ventana existente.

Activa **Configuración > Sistema > Múltiples instancias** para permitir más de una ventana. El ajuste surte efecto tras el siguiente inicio. Una ventana lanzada directamente con un archivo de imagen es independiente cuando las instancias múltiples están activadas.

---

## Desinstalación

### Desinstalación estándar

1. Abre **Configuración de Windows > Aplicaciones > Aplicaciones instaladas**.
2. Busca **CyberViewer**.
3. Elige **Desinstalar**.

El desinstalador elimina el programa instalado, sus accesos directos, las asociaciones creadas por el instalador y la entrada de inicio automático.

### Datos de usuario

Los ajustes de la aplicación y los datos de miniaturas se guardan por separado de los archivos del programa, normalmente en `%APPDATA%\CyberViewer`. Desinstalar no elimina estos datos de usuario.

Para eliminarlos por completo, cierra CyberViewer y borra esa carpeta manualmente después de desinstalar. Esto también borra las preferencias guardadas, los favoritos, el historial reciente y la caché de miniaturas.
