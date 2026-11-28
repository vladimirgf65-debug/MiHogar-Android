# MiHogar para Android

Este repositorio contiene el proyecto Android que empaqueta la aplicación MiHogar original. La app funciona localmente, sin Termux ni servidor, y cada teléfono conserva sus propios datos.

## Primer paso: añadir el proyecto fuente

Descarga el archivo `MiHogar-Android-Source.zip` que se ha preparado y súbelo a la raíz de este repositorio:
1. Abre el repositorio y pulsa **Add file → Upload files**.
2. Selecciona `MiHogar-Android-Source.zip`.
3. Pulsa **Commit changes**.

Ese envío iniciará automáticamente la compilación.

## Obtener el APK

1. Abre la pestaña **Actions**.
2. Entra en **Build MiHogar APK**.
3. Abre la ejecución más reciente cuando termine en verde.
4. Descarga el artefacto **MiHogar-APK**.
5. Extrae `app-debug.apk` y compártelo por Zapya.

## Compatibilidad y privacidad

- Android 6.0 o superior (incluye Android 10).
- Los registros se guardan localmente en cada teléfono; no se envían a un servidor.
- Los datos que ya existan en Chrome/PWA no se transfieren automáticamente al APK. Exporta una copia JSON desde la PWA y restáurala en la app Android.
- El APK generado es de depuración para instalación y pruebas directas; no es un paquete firmado para Google Play.

## Funciones de la app

Ingresos, gastos, ahorros, historial, deudas, objetivos, lista de compras, informes imprimibles, exportación JSON/CSV y restauración de copias.
