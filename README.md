# Control de alimentación

Sube todos los archivos de esta carpeta a la raíz del repositorio de GitHub.

## Archivos
- `index.html`: aplicación.
- `zona1.txt` a `zona6.txt`: servidores en formato `CODIGO|NOMBRE`.
- `ayudas.txt`: un nombre por línea.
- `pastores.txt`: un nombre por línea.

La aplicación carga los ocho archivos `.txt` desde la misma carpeta. Publica el repositorio con GitHub Pages y abre la URL del sitio (no abras `index.html` como archivo local, porque el navegador bloquea `fetch` de los `.txt` desde `file://`).

Las marcas de asistencia y el precio se guardan en el navegador del dispositivo mediante LocalStorage.
