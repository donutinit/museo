# Dirección visual

La interfaz de `www.vondiego.com` parte de una hoja de contacto: tiras de negativos, bordes negros y marcas de lápiz graso. El archivo muestra obra fotográfica y cintas, no una oferta de servicios. Los estilos vigentes están en `src/styles/global.css` y `tokens.css`. Las [otras variantes del sitio](03-deploy-cloudflare.md#variantes-del-sitio) comparten el catálogo y tienen su propia presentación.

## La hoja de contacto

En fotografía, la hoja de contacto se imprime poniendo las tiras contra el papel. Entre cuadros, el negativo va sin exponer e imprime negro. Los códigos de borde aparecen junto a la imagen y el fotógrafo marca con lápiz graso los cuadros que elige.

- El borde negro (`--rebate`) separa los cuadros. El papel (`--papel`) da el color del texto. Los códigos de foto van en ámbar (`--ambar`) y los de cinta en verde (`--verde`). `--grasa` se reserva para el trazo de la marca, no para rellenar superficies. `--polvo` baja el peso de la metadata.
- Archivo Variable, con su eje de ancho, sostiene el lettering de borde y la interfaz. Newsreader Variable es la voz de lectura. No finjas una condensación con `letter-spacing`.
- La tira tiene altura fija para un ancho de pantalla dado. Los cuadros mantienen su proporción: un 9:16 queda angosto y un 16:9, ancho. Alinea a la izquierda y deja que la última tira quede dispareja. Evita recortar la obra, forzar tarjetas uniformes o usar masonry.
- Usa códigos, fechas, duraciones y números de cuadro reales. La marca de lápiz indica foco o hover. Mantén el grano en una sola capa y reserva la fuga de luz para la cabecera.

## Portada y navegación

La portada es la primera pieza audiovisual. La pregunta «¿estás listo?» obtiene el gesto explícito para iniciar la primera cinta con sonido. Conserva los mandos de pausa y sonido después de entrar. Este comportamiento es deliberado solo en `/`; en `/obra`, `/video/[slug]` y otras rutas no se extiende. Señala un problema si el sonido empieza sin el gesto, se pierde el control o el comportamiento sale de portada.

Mantén visible qué es obra, qué es cinta y cómo volver al índice. Las rutas comerciales destinadas a enlaces directos no entran en la navegación ni el sitemap y llevan `noindex, nofollow`.

## Texto y créditos

Escribe en español mexicano, directo. Un lugar, un año, una duración o un detalle de oficio dice más que un elogio genérico. «Metal, altura, herramienta, aire.» encaja con el sitio; «soluciones visuales de alto impacto» no. Evita overlays que le quiten peso a la obra y textos que expliquen lo que el control ya muestra. No hagas promesas de resultados ni afirmaciones médicas en páginas comerciales.

Usa **Von Diego** en el sitio, créditos y documentación pública. `donutinit` queda para identificadores técnicos. El correo público es `contacto@vondiego.com`.

## Historia de la dirección

La paleta y el motivo de la tira empezaron en el README de [`donutinit`](https://github.com/donutinit). Las referencias fueron hojas de contacto de Magnum marcadas con lápiz graso y lettering de borde de Kodak e Ilford. Se consideraron terminal, editorial suizo, anti-diseño y una dirección cinematográfica post-Y2K. La propuesta de hoja de contacto sustituyó la numeración romana decorativa, los encabezados repetidos y la metadata apilada. La portada actual sí conserva el gesto de entrada; el experimento sin él no describe el sitio de hoy.
