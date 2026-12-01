# museo

Archivo visual de Von Diego en Astro estático. El [README](README.md) ubica las seis variantes y sus fuentes compartidas.

## Diseño y rutas

- Conserva la hoja de contacto, las proporciones de la obra y el texto editorial. Usa el CSS y los tokens existentes; evita la estética de agencia. Consulta [dirección visual](docs/05-direccion-visual.md).
- Solo en `/`, la primera cinta puede arrancar con sonido tras el gesto explícito de entrada. Conserva la pausa y el control de sonido. No extiendas ese comportamiento a otras rutas.
- Conserva las redirecciones de `/work/*` a `/obra/*` y de `/video/` a `/obra/#cintas`. Las rutas comerciales ocultas van fuera de la navegación y el sitemap, con `noindex, nofollow`.

## Media y Cloudflare

- La media pesada vive en R2, no en Git. Escribe rutas `/media/...`; `src/lib/media.ts` resuelve el dominio. Usa `<Foto>` en vez de `<img>` y comprueba sus derivados antes de publicar.
- No cambies media, DNS, dominios ni otros Workers sin autorización. Mantén el sitio en el plan gratuito y estima el impacto en R2 antes de cambiar cómo se sirve la media.
- Consulta la [guía de despliegue](docs/03-deploy-cloudflare.md) para AVIF, caché y CI. Nunca copies credenciales al repo, al historial ni a la salida de comandos.

## Trabajo y publicación

- Usa `npm ci` y versiones exactas. No agregues dependencias ni habilites scripts de instalación sin autorización. Si cambias dependencias, corre `npm audit` y reporta el resultado.
- Corre `npm run check` al cambiar código. Si cambias rutas, layout, CSS global o datos de páginas, corre también `npm run build`.
- Respeta cambios ajenos y deja `PLAN.md` fuera de Git. Commits en minúsculas, en una línea, sin trailers.
- Cada push a `main` dispara el despliegue de las seis variantes. Confirma la corrida en Actions; ese despliegue no sube media a R2.
