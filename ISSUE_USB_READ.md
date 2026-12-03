# Issue: fedo~explorer no lee discos externos USB / pendrives

## Estado
Resuelto (v0.2.0)

## Síntoma
Al conectar un disco externo USB o un pendrive, la aplicación no muestra los archivos de audio almacenados en él. La unidad no aparece en el árbol lateral ni es posible navegar hasta ella desde la interfaz.

## Causa raíz
El árbol lateral (`listRoots` en `electron/main.js`) solo enumera las letras de unidad `A:\` a `Z:\` mediante `fs.promises.access()`. Si el sistema no asigna letra al dispositivo, o si la unidad no responde al momento del arranque, no aparece en la lista de "discos". Además, no existía ningún mecanismo para abrir una carpeta arbitraria del sistema de archivos, por lo que el usuario quedaba bloqueado si el USB no se listaba automáticamente.

## Solución implementada
Se agregó un selector de carpeta nativo del SO mediante el módulo `dialog` de Electron (`dialog.showOpenDialog`), accesible desde:

- **Botón de carpeta** en la barra superior (icono `FolderPlus`, título "abrir carpeta").
- **Atajo de teclado `Ctrl + O`**.

El nuevo canal IPC `fedo:openDirectory` abre el diálogo nativo de Windows/macOS/Linux, permitiendo navegar a cualquier unidad montada, incluidos discos externos USB y pendrives, independientemente de su letra de asignación. Una vez seleccionada, la carpeta se carga como cualquier otra del árbol.

### Archivos modificados
- `electron/main.js`: importó `dialog`; agregó `ipcMain.handle('fedo:openDirectory', ...)`.
- `electron/preload.js`: expuso `window.fedo.openDirectory()` al renderer.
- `src/App.jsx`: agregó botón "Abrir carpeta" en la toolbar, función `openDirectory()` y atajo `Ctrl+O`.

## Cómo probar
1. Conectá un disco externo USB o pendrive con archivos de audio.
2. Abrí fedo~explorer.
3. Hacé click en el botón carpeta (ícono `FolderPlus`) en la barra superior, o presioná `Ctrl + O`.
4. Seleccioná la unidad USB en el diálogo nativo y confirmá.
5. Los archivos de audio de esa carpeta deberían aparecer en la tabla central y ser reproducibles.

## Versión
- Corrección incluida en: **v0.2.0**
