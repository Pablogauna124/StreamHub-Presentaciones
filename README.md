# StreamHub — Presentaciones

Repositorio público exclusivo para los videos de presentación de StreamHub.

## Estructura

- `presentaciones.json`: configuración y calendario de campañas.
- `videos/presentacion_base.mp4`: presentación habitual.
- `videos/`: videos temáticos por fecha o acontecimiento.

## Funcionamiento

StreamHub consulta `presentaciones.json` al iniciar. Descarga el video correspondiente si hay una versión nueva y lo guarda localmente. Si no hay conexión o falla la descarga, conserva y reproduce el último video válido; la presentación incluida en la APK queda como respaldo inicial.

## Fechas

Las fechas del calendario se interpretan en la zona horaria local del dispositivo. Los intervalos `desde` y `hasta` son inclusivos.

No subir aquí listas M3U, credenciales ni datos privados de canales.
