# AGENTS.md

Sitio de la app Frusita, sub-sitio del sitio personal publicado por GitHub Pages en
<https://reduardo7.github.io/frusita/>. Es autocontenido: `styles.css` y `assets/` propios,
paleta de marca tomada de la app y rutas relativas; está enlazado desde el índice de la raíz.
Todo lo de este directorio se describe acá; el `AGENTS.md` de la raíz cubre solo la raíz del
repo (comandos, NVM, estilo).

HTML + CSS planos, sin JavaScript, sin build, sin dependencias, sin tests. Push a `master`
es el deploy: GitHub Pages sirve el repo tal cual.

## Estructura

- Español (canónico): `index.html`, `privacy.html`, `terms.html`.
- Inglés: `en/index.html`, `en/privacy.html`, `en/terms.html` — espejo página por página.
- `styles.css` es único y lo comparten las 6 páginas.
- `assets/icon.png`: favicon, `apple-touch-icon` y logo de la cabecera, mostrado a 32×32.
  `assets/feed.jpg`: captura del feed en el hero; conservá los `width`/`height` para que no
  salte el layout.
- `privacy.html` es la URL declarada en la ficha de Google Play de `com.frusita.app`: no la
  muevas, renombres ni redirijas. El `index.html` de la raíz del repo enlaza a `/frusita/`, y
  `terms.html` se enlaza desde el pie de todas las páginas.

## Comandos

Desde la raíz del repo (con NVM cargado; `node`/`npm` no están en `PATH`):

```bash
npm run start:frusita   # ROOT=frusita PORT=3003 → http://127.0.0.1:3003/
```

Sirve este directorio como raíz del sitio, así que el home queda en `/` y la versión en
inglés en `/en/`. Igual que GitHub Pages: `/en` responde 301 a `/en/` y `/en/` sirve su
`index.html`. No hay lint, format ni test: verificá cargando las páginas en el navegador.

## Bilingüismo

- Cada página española tiene su espejo en `en/`, con el mismo orden de secciones y las mismas
  fechas (`Última actualización: 3 de diciembre de 2026` / `Last updated: December 3, 2026`).
  Un cambio de copy se hace en las dos versiones, aunque el pedido mencione una sola.
- `hreflang` recíproco (`es`, `en`, `x-default` → español) en las 6 páginas; `canonical`
  apunta a la página misma. Mantené ambos al agregar o mover páginas.
- Selector de idioma: `div.lang-switch` dentro de `.site-nav`, con un `<span aria-current="true">`
  para el idioma actual (no es enlace) y un único `<a>` al equivalente exacto (home→home,
  privacidad→privacidad, términos→términos), no al home.
- Los `id` de sección están localizados (`#terceros` en ES, `#third-parties` en EN). Al
  enlazar entre páginas usá el ancla del idioma de destino; no copies el `id` del otro idioma.
- `<html lang>` correcto por versión y `lang="es"` / `lang="en"` en los enlaces del selector.

## Rutas relativas

- Páginas de la raíz: `styles.css`, `assets/…`, `privacy.html`, `terms.html`, `./`.
- Páginas en `en/`: `../styles.css`, `../assets/…`.
- Dentro de `en/`, la navegación interna usa `./` (logo, Home, breadcrumb, pie, "Back to
  Frusita") para no salir al español. El único enlace que cruza de idioma es el selector `ES`
  (`../privacy.html`, `../terms.html`, `../`).
- Solo van URLs absolutas en `canonical`, `hreflang`, `og:*` y el enlace a Google Play.

## Marcado y CSS

- Cabecera sticky: `.site-header` > `.wrap .site-header__inner` con `.brand` y `nav.site-nav`.
  `--header-h` (68px) alimenta `scroll-padding-top` y el `top` del TOC sticky: si cambiás la
  altura de la cabecera, actualizá la variable.
- En móvil (≤780px) el menú colapsa y deja solo el acceso a la política y el selector, por la
  regla `.site-nav > a:not(.nav-privacy)`. Un enlace nuevo tiene que ser `<a>` hijo directo de
  `.site-nav` para respetarla; el selector va en un `<div>`, nunca como `<a>`.
- Home: `.hero`, `.section`, `.features`, `.privacy-band`, `.chips`, `.badges`.
  Páginas legales: `.doc` con `.doc__grid` (`.toc` + `.doc__body`), y bloques `.note`,
  `.contact-card`, `.table-wrap`, `.link-list--inline`, `.doc__back`.
- Breakpoints: 900px (la grilla legal pasa a una columna y el TOC deja de ser sticky),
  860px (hero y features a una columna), 780px (menú), 480px (cabecera compacta).
- Colores y medidas salen de las variables de `:root` (`--berry`, `--leaf`, `--surface`,
  `--border`, `--radius`, `--max`…). No introduzcas colores sueltos; los `rgb(… / %)` de
  degradados y sombras son la convención existente.
- Accesibilidad: skip link, `aria-current` en la página actual, `aria-label` en los `nav`,
  foco visible, `prefers-reduced-motion` y estilos de impresión que ocultan cabecera, pie y
  TOC. Mantenelos al tocar el layout.
- Formato: 2 espacios, LF, 100 columnas, comillas simples en CSS. Prettier no está instalado;
  imitá el estilo del archivo (atributos largos en su propia línea; los `content="…"` de los
  `meta` quedan en una sola línea larga, eso es esperado).

## Contenido legal

- Datos fijos: desarrollador **Eduardo Daniel Cuomo**, Argentina, paquete `com.frusita.app`,
  contacto `eduardo.cuomo.ar+frusita@gmail.com`. No inventes domicilios, fechas ni
  responsables.
- La política y los términos tienen que seguir coincidiendo con la app: sin cuentas ni backend
  propio, preferencias solo en el dispositivo, video desde YouTube, anuncios de Google AdMob
  no personalizados con tratamiento infantil (sin AAID/IDFA), único permiso de internet.
- Enlaces externos con `target="_blank" rel="noopener"` y la flecha la aporta
  `.link-list--inline a::after`; no la escribas a mano.

## Gotchas

- No agregues JavaScript, frameworks, bundler ni analítica: el sub-sitio es estático a
  propósito. Tampoco un paso de build.
- No hay `.nojekyll` en el repo, así que GitHub Pages sigue procesando con Jekyll: un archivo
  o carpeta que empiece con `_` no se publica. Evitá ese prefijo (o agregá `.nojekyll` antes).
- El error más fácil de cometer es una ruta relativa: `assets/…` en la raíz, `../assets/…` en
  `en/`. Después de tocar el header o el pie, revisá las 6 páginas en ambos idiomas y también
  a ~360px de ancho.
