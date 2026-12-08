# Cómo publicar en segundaoportunida.com

Web del despacho **Aserjuris** (Pedro Jesús Palma Mañas, abogado y administrador
concursal, Colegio de Abogados de Almería). Sitio estático, sin framework ni
proceso de compilación: lo que hay en este repositorio es exactamente lo que se
sirve.

- **Producción:** https://segundaoportunida.com
- **Netlify siteId:** `cb3a4e3c-efdc-4fac-acc3-26ccbb19bbca`
- **Despliegue:** ver abajo. **Desde una sesión de Claude no se puede desplegar
  directamente**: la red de la sesión solo permite registros de paquetes y
  GitHub, y toda conexión a `api.netlify.com` y a `netlify-mcp.netlify.app` se
  rechaza con un 403 del proxy de salida. Comprobado el 8 de diciembre de 2026.

### Cómo se publica, entonces

Por orden de preferencia:

1. **Lo recomendable: conectar este repositorio a Netlify.** En el panel de
   Netlify, en el proyecto `segundaoportunida`, *Site configuration → Build &
   deploy → Link repository*, y elegir `PETERMIA/segundaoportunida-web` (rama
   `main`, sin comando de compilación, directorio de publicación `.`). A partir
   de ahí, cada `push` a `main` despliega solo y no hace falta tocar nada más.
   Es un ajuste que se hace una vez.
2. **Añadir los dominios de Netlify a la lista permitida** de la sesión, en
   claude.ai → Ajustes → Capacidades (en plan de equipo, lo hace el
   administrador). Con `api.netlify.com` y `netlify-mcp.netlify.app`
   permitidos, el despliegue desde la sesión funciona.
3. **Subida manual:** generar un ZIP del directorio de publicación y arrastrarlo
   al panel de Netlify. Es lo que se venía haciendo.

Mientras no esté hecho el punto 1 o el 2, **el trabajo se entrega como archivos
y lo sube una persona**. Un commit en GitHub no publica nada por sí solo.

### Preparar el directorio de publicación

No se despliega el repositorio tal cual: `.git`, `.gitignore` y este propio
`PUBLICAR.md` no deben acabar en la web. Copia solo los archivos del sitio a un
directorio limpio y despliega desde ahí:

```bash
mkdir -p /tmp/deploy && rm -rf /tmp/deploy/*
cd /home/claude/segundaoportunida-web
cp *.html *.webp *.png *.jpg *.mp4 *.xml *.txt /tmp/deploy/
ls /tmp/deploy | wc -l    # tienen que ser 31 (29 originales + los que hayas añadido)
```

## ⚠️ Lo único que no se puede hacer mal

**Netlify sustituye el sitio entero en cada despliegue.** No añade archivos: los
reemplaza todos. Desplegar un directorio incompleto borra la web.

Antes de cada despliegue, comprueba que el directorio tiene **los 29 archivos
del sitio** (el repositorio tiene además `.gitignore` y este `PUBLICAR.md`, que
no cuentan y no molestan):

```bash
ls | wc -l
ls index.html video-aserjuris.mp4 logo-aserjuris.png equipo-*.webp sitemap.xml
```

Si falta cualquiera de ellos, **no despliegues**.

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

1. **Copia una plantilla.** `supremo-deuda-publica-2026.html` es la referencia
   más reciente y la mejor base para una novedad jurisprudencial.

2. **Nombre del archivo:** minúsculas con guiones, descriptivo, sin fecha salvo
   que la novedad la necesite. Ejemplo: `revocacion-exoneracion-ocultacion.html`.

3. **En el `<head>`, cambia:**
   - `<title>` — 55-60 caracteres, con el término por el que se busca.
   - `<meta name="description">` — 150-160 caracteres.
   - `<link rel="canonical">` — la URL nueva.
   - Las etiquetas `og:` y `twitter:` (título, descripción, url).
   - El bloque JSON-LD `Article`: `headline`, `description`, `datePublished`,
     `dateModified` y `mainEntityOfPage`.

4. **En el cuerpo:** el `<h1>`, el subtítulo y el contenido.

5. **Enlázalo desde la home.** En `index.html`, dentro de `<div class="posts">`,
   añade la tarjeta como **primera** del bloque:

   ```html
   <a class="post reveal" href="/NOMBRE.html">
     <span class="post-tag">Novedad · 2026</span>
     <h3>TITULAR</h3>
     <p>DOS LÍNEAS DE RESUMEN</p>
     <span class="post-more">Leer artículo →</span>
   </a>
   ```

6. **Añádelo al `sitemap.xml`**, con la fecha de hoy, y actualiza también el
   `lastmod` de la home:

   ```xml
   <url><loc>https://www.segundaoportunida.com/NOMBRE.html</loc><lastmod>AAAA-MM-DD</lastmod><priority>0.9</priority></url>
   ```

7. **Commit, push y despliegue** (con la comprobación de los 29 archivos antes).

8. **Comprueba** que la URL nueva responde y que la home enlaza a ella.

## Reglas editoriales

Esto lo firma un abogado en ejercicio. Las reglas no son de estilo, son de
responsabilidad profesional.

- **Sin fuente primaria no se publica.** Sentencias verificadas en **CENDOJ**,
  normas en el **BOE** o el **BOJA**, criterios administrativos en su resolución
  oficial. Una nota de prensa, aunque sea de otro despacho, no basta para
  publicar: solo sirve para detectar que la novedad existe.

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

## Pendiente

- Los números de colegiado y las titulaciones del equipo siguen sin constar en
  el aviso legal: faltan los datos.
- Hay reseñas y filas del registro de resoluciones en la home que son de
  ejemplo. Sustituir por datos reales cuando se tengan.
