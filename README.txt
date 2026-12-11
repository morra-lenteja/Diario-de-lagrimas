# Diario de Lágrimas

Aplicación web progresiva (PWA) pensada para Android.

## Archivos
- `index.html`: aplicación completa.
- `manifest.webmanifest`: nombre, icono y modo instalable.
- `sw.js`: caché para uso sin conexión.
- `icon.svg`: icono.

## Cómo probarla
Abre `index.html` en un navegador para probar las funciones básicas. Para instalarla como aplicación y habilitar el modo sin conexión, debe publicarse en un sitio con HTTPS (por ejemplo, GitHub Pages).

## Privacidad y datos
Los registros se guardan en `localStorage` del navegador de este dispositivo. No se transmiten a un servidor. Exporta periódicamente una copia JSON desde “Privacidad y copia”. Si borras los datos del navegador, desinstalas el navegador o cambias de dispositivo, restaura primero una copia de seguridad.

## Publicar con GitHub Pages
1. Crea un repositorio nuevo en GitHub.
2. Sube los cuatro archivos manteniendo sus nombres.
3. En Settings > Pages, selecciona Deploy from a branch y la rama `main`, carpeta `/root`.
4. Abre la URL HTTPS que GitHub Pages te proporcione desde Chrome en Android.
5. Usa el menú de Chrome > “Instalar aplicación” o “Agregar a pantalla principal”.

Esta primera versión no sincroniza entre dispositivos y no tiene bloqueo con contraseña. Para mayor privacidad, activa el bloqueo de pantalla de Android y no compartas el dispositivo desbloqueado.
