# Cómo publicar en segundaoportunida.com

Web del despacho **Aserjuris** (Almería). Sitio estático, sin framework ni
proceso de compilación: lo que hay en este repositorio es exactamente lo que se
sirve en https://segundaoportunida.com.

## Cómo se publica

**Despliegue continuo desde este repositorio.** El proyecto de Netlify está
conectado a la rama `main`, sin comando de compilación y con directorio de
publicación `.`. Basta con hacer push a `main`: Netlify compila y publica sola
en menos de un minuto.

Después, comprobar que el despliegue salió del commit correcto: su `commit_ref`
tiene que coincidir, y `manual_deploy` tiene que ser `false`.

> Desde una sesión de Claude no se puede desplegar a mano: `api.netlify.com` y
> `netlify-mcp.netlify.app` quedan fuera de la red permitida. No hace falta, el
> push ya despliega. El conector de Netlify sí sirve para *consultar* el estado.

### Archivos que no se sirven

`_redirects` manda a la home la documentación interna (`PUBLICAR.md`,
`.gitignore`). Si añades otro archivo de uso interno, añádelo también ahí.

## Estructura

| Qué | Dónde |
| --- | --- |
| Home, con todas las secciones y los formularios | `index.html` (~220 KB) |
| Artículos | un `.html` por artículo en la raíz (~60 KB cada uno) |
| Páginas legales | `aviso-legal.html`, `politica-privacidad.html`, `politica-cookies.html` |
| Imágenes | `.webp` del equipo (con variante `@600` para móvil), `logo-aserjuris.png`, `og-image.jpg`, `favicon.png` |
| Vídeo de portada | `video-aserjuris.mp4` + `video-poster.webp` |
| Indexación | `sitemap.xml`, `robots.txt` |

Cada archivo HTML lleva **el CSS del sitio incrustado**. Por eso pesan lo que
pesan y por eso un artículo nuevo se hace copiando otro, nunca desde cero.

### Cosas que no se tocan

- La cabecera, el pie y el selector de oficinas.
- El bloque de consentimiento y el aviso de cookies: implementan Consent Mode v2
  y la etiqueta de Google Ads solo se carga después del consentimiento.
- Los textos legales y el contenido de las páginas legales.
- Los formularios de Netlify (`data-netlify="true"` y el campo oculto
  `form-name`). Si se rompe el `form-name`, los envíos dejan de llegar al correo.

## Añadir un artículo

1. **Copia una plantilla.** `revocacion-exoneracion-ocultacion.html` es el
   modelo más completo y el que lleva bien puesta la fecha.

2. **Nombre del archivo:** minúsculas con guiones, descriptivo, sin fecha salvo
   que la novedad la necesite.

3. **En el `<head>`, cambia:** `<title>` (55-60 caracteres), la meta
   description (150-160), el `<link rel="canonical">`, las etiquetas `og:` y
   `twitter:`, y el bloque JSON-LD `Article` (`headline`, `description`,
   `datePublished`, `dateModified`, `mainEntityOfPage`).

4. **En el cuerpo:** el `<h1>`, el subtítulo y el contenido.

5. **La fecha de publicación va en cuatro sitios:**
   - al final del `<p class="post-meta">`: ` · <time datetime="AAAA-MM-DD">8 de diciembre de 2026</time>`
   - `datePublished` y `dateModified` en el JSON-LD
   - en la tarjeta de la home, antes del `<span class="post-more">`:
     `<time class="post-date" datetime="AAAA-MM-DD">8 dic 2026</time>`
   - el `<lastmod>` del `sitemap.xml`

   Al actualizar un artículo antiguo se cambia `dateModified` y `lastmod`, pero
   **no** `datePublished`.

6. **Enlázalo desde la home.** En `index.html`, dentro de `<div class="posts">`,
   como **primera** tarjeta del bloque:

   ```html
   <a class="post reveal" href="/NOMBRE.html">
     <span class="post-tag">Novedad · 2026</span>
     <h3>TITULAR</h3>
     <p>DOS LÍNEAS DE RESUMEN</p>
     <time class="post-date" datetime="AAAA-MM-DD">8 dic 2026</time>
     <span class="post-more">Leer artículo →</span>
   </a>
   ```

7. **Añádelo al `sitemap.xml`** con `<priority>0.9</priority>` y actualiza el
   `lastmod` de la home.

8. **Commit y push.** Y comprueba que la URL nueva responde.

## Reglas editoriales

Esto lo firma un abogado en ejercicio. No son reglas de estilo, son de
responsabilidad profesional.

- **Sin fuente primaria no se publica.** Sentencias verificadas en **CENDOJ**,
  normas en el **BOE** o el **BOJA**, criterios administrativos en su resolución
  oficial. Una nota de prensa, aunque sea de otro despacho, solo sirve para
  detectar que la novedad existe.

  El buscador del CENDOJ responde por GET a:

  ```
  https://www.poderjudicial.es/search/search.action?action=query&sort=IN_FECHARESOLUCION%3Adecreasing&recordsPerPage=10&databasematch=AN&start=1&TEXT=ES%3ATS%3A2026%3A4484
  ```

  Cambiando el valor de `TEXT` por el ECLI (urlencoded) o por términos de
  búsqueda. Devuelve fecha, sala, nº de resolución, ponente, nº de recurso y el
  resumen oficial de la Sala. Esos cinco datos van citados en el artículo.

- **Nunca los nombres de las partes**, aunque aparezcan en prensa.
- **No se prometen resultados** ni se incita al pleito (art. 6 del Código
  Deontológico). «Si estás en esta situación, puedes consultarlo» vale;
  «reclama ya» no.
- **Aviso al pie de cada artículo:** «Información general. Cada caso requiere un
  análisis concreto.»
- **No se inventa ningún dato del despacho:** ni número de colegiado, ni
  titulaciones, ni cifras de casos. Si no se tiene, no se pone.
- Al clasificar: una norma publicada en el BOE ya es ley (cita la fecha de
  entrada en vigor, no la de publicación); un proyecto de ley nunca es «ya
  puedes»; una sentencia del Supremo crea doctrina solo si hay dos o más en el
  mismo sentido o es del Pleno, y si es aislada hay que decirlo; una de
  Audiencia o TSJ es el criterio de ese tribunal, no una regla general.
- Si una novedad deja desfasado un artículo anterior, actualízalo también.
