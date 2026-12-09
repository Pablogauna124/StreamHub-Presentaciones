# StreamHub — Presentaciones

Repositorio público para publicar el video de presentación de StreamHub.

## Cómo cambiar el video

1. Abrí la carpeta `videos` de este repositorio.
2. Subí un archivo llamado exactamente `presentacion.mp4`.
3. Si ya existe, reemplazalo por el nuevo video.

No hay que editar configuraciones, JSON, fechas ni calendarios.

## Funcionamiento en StreamHub

- Si existe `videos/presentacion.mp4`, la aplicación descarga y utiliza esa presentación.
- Si todavía no existe, utiliza el video predeterminado incluido en la APK.
- Si no hay Internet o falla una descarga, conserva el último video remoto válido. Si nunca descargó uno, utiliza el video incluido en la APK.
- La aplicación comprueba si hay una versión nueva al iniciar y la descarga en segundo plano; el video actualizado se utiliza desde el siguiente inicio.

No subir aquí listas M3U, URLs privadas de canales, credenciales ni otros datos sensibles.
