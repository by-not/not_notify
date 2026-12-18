# Cambios en not_notify

Versión anterior [a2047e9](https://github.com/by-not/not_notify/tree/a2047e99a97eedbb0034e435cf6e0d8c39bc460d). [Comparar con main](https://github.com/by-not/not_notify/compare/a2047e99a97eedbb0034e435cf6e0d8c39bc460d...main).

- Los cinco canales actualizan las cadenas directamente cuando se conserva la altura del aviso.
- Los temporizadores comprueban la generación del slot. Un vencimiento anterior ya no puede eliminar un aviso que lo reemplazó.
- Se ajustaron el tratamiento del texto y los saltos de línea. Puedes configurar el ancho con `MAX_WIDTH_MESSAGE` y redirigir el sonido con `NOTIFY_PLAY_SOUND`.

## Migración y prueba

Conserva los límites de cada canal antes del include. Muestra un aviso de un segundo, retíralo enseguida y crea otro de cinco segundos en la misma posición. Al pasar el primer segundo debe seguir visible el segundo. Cambia después el texto por uno de varias líneas y revisa el espacio entre avisos.
