[English](Backup) · **Español**

# Copias de seguridad

CyberViewer hace copias de los ajustes compatibles y de los favoritos, tanto de forma programada como bajo demanda. Todo está en **Configuración → Respaldo y datos**.

## Exportar e importar

La acción **Exportar** guarda una copia JSON con los ajustes compatibles y los favoritos. La acción **Importar** lee una copia JSON compatible y restaura esos valores.

Los archivos de copia se validan antes de aplicarse. Los favoritos se sanean y las rutas duplicadas se eliminan.

## Copias programadas

La sección **Copia automática** guarda ajustes y favoritos según una programación, activada por defecto:

| Ajuste | Descripción |
|---|---|
| **Copias programadas** | Activa o desactiva las copias programadas |
| **Frecuencia** | Crea una copia en cada inicio, cada hora, a diario, semanal o mensual. Diaria es el valor predeterminado |
| **Copias a conservar** | Conserva hasta 50 copias; los archivos más antiguos por encima del límite se eliminan. Por defecto se conservan cinco |
| **Ubicación** | Usa la carpeta de datos predeterminada de la aplicación o elige una carpeta |
| **Copiar ahora** | Crea una copia inmediatamente |

La lista **Copias disponibles** muestra cada archivo con su fecha y ofrece **Restaurar** y **Eliminar**. Restaurar reemplaza las preferencias y los favoritos actuales con la copia elegida; antes se guarda automáticamente una copia de seguridad del estado actual.

## Qué no incluye una copia

Los datos de sesión se quedan en local y aparte de las copias de ajustes, así que las pestañas y vistas anteriores no se restauran desde una copia. Desactivar la opción de sesión elimina la sesión guardada. La caché de miniaturas también queda fuera de la copia; vacíala desde Configuración y deja que CyberViewer la regenere.

## Relacionado

- [Configuración](Settings-es) — Datos y diagnóstico, actualizaciones y restablecimiento de fábrica
- [Visualización](Viewing-es) — restauración de sesión y caché de miniaturas
- [Instalación y configuración](Installation-and-Setup-es) — dónde se guardan los ajustes
