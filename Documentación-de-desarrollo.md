# Desarrollo

## Aplicación

El sitio es una aplicación estática en español construida con Next.js, React y TypeScript, y publicada en GitHub Pages. No hay servidor de aplicación ni catálogo consultado durante las peticiones: el catálogo se lee y se agrupa durante la compilación; el navegador recibe HTML y archivos estáticos. La búsqueda de materias y el filtro de parciales funcionan en el navegador.

El archivo de exámenes es la entrada de compilación. Su estructura está bajo `exams/<escuela>/<materia>/`; las materias no coordinadas pueden incluir una carpeta de profesor y los exámenes de verano van bajo `verano/`. Los metadatos opcionales son `metadata.json` en la carpeta de escuela o materia. `scripts/archive-metadata.js` valida esos datos y `scripts/archive-filenames.js` interpreta y ordena los nombres PDF.

## Dónde cambiar cada cosa

| Ruta | Responsabilidad |
| --- | --- |
| `src/app/page.tsx` | Portada y enlaces antiguos |
| `src/app/privacidad/page.tsx` | Página de privacidad |
| `src/app/[school]/page.tsx` | Directorio de una escuela |
| `src/app/[school]/[subject]/page.tsx` | Página de una materia |
| `src/components/course-exams.tsx` | Exámenes agrupados por profesor, año y semestre |
| `src/components/` | Navegación, búsqueda, filtro, vista previa de PDF y estilos de componentes |
| `src/lib/` | Catálogo, agrupación de exámenes, etiquetas y rutas |
| `scripts/` | Preparación del archivo, imágenes sociales, vista previa y verificación |

Las rutas definen sus metadatos y enumeran las páginas a exportar con `generateStaticParams()`. `[school]` y `[subject]` son partes variables de la URL; no son carpetas que deba crear para cada materia. La dirección pública conserva el prefijo `/examenes-anteriores-itcr/`.

Mantenga la lectura del catálogo durante la compilación y entregue a los componentes cliente solo los datos que necesitan.

Los estilos de cada componente viven en CSS Modules (`*.module.css`) junto al componente, con sus reglas móviles en el mismo archivo. Se conservan algunas clases sin transformar como enlaces para los filtros del navegador y las comprobaciones; las clases generadas por CSS Modules son las que aplican los estilos. Reserve `src/app/globals.css` para tokens, reset y reglas globales de accesibilidad. Los scripts `.mjs` son módulos ES de Node; `.js` conserva CommonJS para los módulos auxiliares que se cargan con `require`. `domain.mjs` contiene lógica reutilizable y `domain.d.mts` declara sus tipos para TypeScript. Los módulos compartidos se pueden ejecutar directamente desde Node y también importar desde la aplicación.

## Preparar el entorno

Se requiere Node.js 22 o posterior (`.nvmrc` fija la versión 22) y npm. Clone el archivo como repositorio hermano, conservando su historial Git completo; las fechas de adición de exámenes se calculan a partir del primer commit que añadió cada PDF.

```sh
git clone https://github.com/rgdan/examenes-anteriores-itcr
git clone https://github.com/rgdan/examenes-anteriores-itcr-archivos
cd examenes-anteriores-itcr
npm ci
EXAMS_DIR=../examenes-anteriores-itcr-archivos npm run dev
```

Abra <http://localhost:3000/examenes-anteriores-itcr/>. `EXAMS_DIR` acepta una ruta relativa al directorio actual o una ruta absoluta. Si no se define, se usa `exams/` dentro de la aplicación; coloque allí un archivo local autorizado si prefiere esa opción. `exams/` está ignorado por Git. No borre ni reemplace una carpeta de archivo existente: mantenga el archivo en su repositorio separado y apunte `EXAMS_DIR` a él.

## Compilar, previsualizar y comprobar

`npm run dev` y `npm run build` preparan el archivo automáticamente. La compilación exporta el sitio a `out/`; para servir esa exportación localmente:

```sh
EXAMS_DIR=../examenes-anteriores-itcr-archivos npm run build
npm run preview
```

La vista previa queda en <http://localhost:3000/examenes-anteriores-itcr/>. También se pueden ejecutar las comprobaciones por separado:

```sh
npm test
npm run typecheck
npm run verify
npx playwright install chromium
npm run test:browser
```

`npm test` ejecuta las pruebas de Node; `typecheck` comprueba TypeScript; `verify` inspecciona el HTML, las imágenes sociales y los PDF exportados; `test:browser` ejecuta las interacciones en Chromium. Las comprobaciones del navegador también actualizan capturas en `docs/images/`; incluya esos cambios en un commit solo si documentan un cambio visual intencional.

Playwright necesita que Chromium esté instalado; en CI se instala con `npx playwright install --with-deps chromium`.

## Preparación del archivo y artefactos

La sección «Agregados recientemente» agrupa los PDF por materia y día en Costa Rica y muestra los últimos tres grupos. Corregir un PDF o reconstruir el sitio no cambia su fecha inicial. Si el archivo local no tiene historial Git, la sección se oculta; un clon superficial produce un error que pide obtener el historial completo.

`scripts/generate-index.js` valida carpetas, nombres y metadatos y genera `.generated/index.json`. `scripts/prepare-assets.mjs` añade las fechas obtenidas del historial Git y copia los PDF indexados y recursos locales a `public/`. `scripts/generate-og.mjs` produce las imágenes Open Graph. Next.js genera el sitio estático en `out/`; `scripts/verify-export.mjs` comprueba la exportación y `scripts/preview.mjs` la sirve localmente.

`.generated/`, `public/`, `.next/`, `out/`, `node_modules/`, `exams/` y los resultados de Playwright son artefactos locales ignorados por Git. No los agregue al commit. En particular, conserve separado el repositorio de exámenes: la preparación vuelve a crear `public/exams/` para la exportación.

## GitHub Actions

`.github/workflows/pages.yml` compila y valida en cada push, ejecución manual o evento `repository_dispatch` de tipo `exams_archive_updated`; solo despliega cuando la rama es la predeterminada. El workflow revisa el archivo externo en `exams/` con historial completo (`fetch-depth: 0`). En los secretos del repositorio de la aplicación, `ARCHIVE_READ_TOKEN` permite leer el repositorio del archivo. El workflow del archivo usa su secreto `DISPATCH_TOKEN` para enviar el evento a la aplicación. Son secretos distintos; sus valores no deben guardarse en el repositorio.
