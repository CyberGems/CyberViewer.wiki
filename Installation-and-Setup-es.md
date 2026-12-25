[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía cubre la instalación de CyberViewer en Windows, la ejecución desde el código fuente, la gestión de integraciones y cómo mantener la app actualizada.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 u 11 de 64 bits |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 2 GHz o equivalente |
| **Memoria** | 4 GB |
| **Espacio en disco** | ~250 MB |
| **Entorno de ejecución** | Ninguno (Electron incluye todas las dependencias) |
| **Privilegios** | Usuario estándar |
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

El instalador también crea accesos directos en el menú Inicio y el escritorio, e incluye tanto la aplicación como su runtime de Electron. Sus propias pantallas siguen el idioma de presentación de Windows e incluyen inglés, español, alemán, francés, italiano y portugués, los mismos seis idiomas que la app.

### Versión portable

1. Descarga `CyberViewer-Portable-<version>.exe` desde [GitHub Releases](https://github.com/CyberGems/CyberViewer/releases/latest).
2. Guárdalo en la carpeta donde quieras conservar el ejecutable portable.
3. Ejecútalo directamente. No hace falta ningún asistente de instalación.

La versión portable guarda sus ajustes, sesión, copias de seguridad y caché de miniaturas en una carpeta `data` junto al ejecutable, así que todo el conjunto puede viajar en un USB.

La versión portable no aplica automáticamente las asociaciones de archivos del instalador. Usa Aplicaciones predeterminadas de Windows si quieres asociar tipos de imagen, video o audio manualmente.

---

## Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen para un instalador o una versión portable nuevos mientras se consolida su reputación. Es lo esperado en una versión sin firma.

Para continuar con un archivo en el que confías:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

Ejecuta un archivo descargado solo después de comprobar que procede de la página oficial de [GitHub Releases](https://github.com/CyberGems/CyberViewer/releases).

---

## Primer arranque

En el primer inicio con un perfil nuevo, CyberViewer abre la configuración rápida de tres pasos:

1. **Bienvenida**: elige el idioma de la interfaz, el tema de apariencia y el color de acento
2. **Sistema**: elige si al cerrar CyberViewer permanece en la bandeja del sistema, activa la opción del menú contextual del Explorador de Windows, restaura la sesión anterior al iniciar y abre Aplicaciones predeterminadas de Windows si quieres usar CyberViewer como visor multimedia predeterminado
3. **Listo**: consejos rápidos para abrir un archivo, recorrer una carpeta, usar pantalla completa y mostrar u ocultar la ventana

Usa **Omitir** o el botón de cerrar para terminar antes; los perfiles existentes omiten la configuración rápida automáticamente. Para volver a abrirla, usa **Configuración → General → Configuración rápida → Mostrar configuración rápida**.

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

`npm run i18n:sync` regenera `i18n/ui.json`, `i18n/ui.js`, `i18n/menu.json` e `i18n/tray.js` desde `i18n/locales/<code>.json`. Edita solo los catálogos.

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

1. CyberViewer comprueba si hay una versión nueva al iniciar cuando **Avisos de actualización** está activado en **Configuración > Sistema** (viene activado por defecto).
2. También puedes elegir **Ayuda > Buscar actualizaciones** o usar **Acerca de > Buscar actualizaciones**.
3. Si hay una actualización disponible, aparece un botón en la barra de título. Ábrelo para leer las notas de la versión y elige **Actualizar ahora**, o **Descargar en segundo plano** para seguir trabajando.
4. Cuando la descarga esté lista, elige **Reiniciar para actualizar**.

Al iniciar la instalación se muestra primero el aviso de cambios sin guardar cuando quedan rotaciones u otros cambios de imagen sin guardar: cancela para seguir trabajando o descarta para cerrar e instalar.

Las imágenes pegadas o soltadas sin ruta cuyos datos conserva la restauración de sesión no activan este aviso al salir o actualizar; al cerrar sus pestañas sigue apareciendo. La descarga y la instalación siempre las solicita el usuario. Las versiones portables no pueden actualizarse por sí mismas desde la app, así que descarga un ejecutable portable nuevo desde Releases.

---

## Bandeja del sistema

Consulta [Bandeja del sistema](System-Tray-es) para la tarjeta de la bandeja, todas las entradas del menú y las opciones asociadas.

---

## Menú contextual del Explorador

Abre **Configuración > Sistema > Menú contextual** para añadir una acción de CyberViewer al menú contextual del Explorador de Windows para archivos de imagen compatibles. Al hacer clic derecho en uno aparece una entrada de vista previa con una miniatura, el icono de la app y una etiqueta en el idioma de la interfaz; al elegirla se abre el archivo en CyberViewer. La integración se guarda para el usuario actual de Windows y se puede desactivar desde el mismo ajuste.

![Entrada de vista previa en el menú contextual del Explorador con una miniatura de CyberGems](images/wiki-explorer-preview-es.png)

*La entrada de vista previa de CyberViewer en el menú contextual del Explorador.*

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
