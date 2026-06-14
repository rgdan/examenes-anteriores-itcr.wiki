## Arquitectura

- **Frontend:** Archivos estáticos en la raíz del proyecto (`index.html`, `app.js`, `styles.css`).
- **Generador de Índice:** `scripts/generate-index.js`.
- **Archivo de Datos:** `index.json` (se genera automáticamente).
- **Origen del Contenido:** Repositorio externo `rgdan/examenes-anteriores-itcr-archivos` (con la estructura `<escuela>/<materia>/<archivo>.pdf` en la raíz del repositorio).
- **Archivos de Metadatos:**
  * `exams/<escuela>/metadata.json`
  * `exams/<escuela>/<materia>/metadata.json`
  * La propiedad `EsCatedrado` ahora pertenece de forma exclusiva a los metadatos de la materia.
- **CI/CD:** `.github/workflows/pages.yml`.

---

## Desarrollo Local

### Configuración Inicial
La primera vez, copie el contenido de la raíz del repositorio de archivos dentro de la carpeta `exams/` de este repositorio ejecutando estos comandos:

git clone https://github.com/rgdan/examenes-anteriores-itcr-archivos /tmp/examenes-anteriores-itcr-archivos
rm -rf exams
mkdir -p exams
cp -a /tmp/examenes-anteriores-itcr-archivos/. exams/
rm -rf exams/.git

### Actualizar la Copia Local
Sincronice los exámenes locales antes de realizar pruebas con las siguientes instrucciones:

```bash
git -C /tmp/examenes-anteriores-itcr-archivos pull --ff-only
rm -rf exams
mkdir -p exams
cp -a /tmp/examenes-anteriores-itcr-archivos/. exams/
rm -rf exams/.git
```

### Generar el Índice
Ejecute el script para actualizar el archivo de datos:

```bash
node scripts/generate-index.js
```

**Notas:**
- El contenido de la carpeta `exams/` está excluido en el `.gitignore` de este repositorio.
- La fuente oficial de la información sigue siendo `rgdan/examenes-anteriores-itcr-archivos`; este repositorio utiliza una copia local a modo de captura (*snapshot*) de la carpeta `exams/` para propósitos de compilación y pruebas.

### Levantar Servidor Local
Por ejemplo, puede utilizar Python para levantar el entorno:

```bash
python3 -m http.server 8000
```

Abra el sitio en su navegador:
- http://localhost:8000

---

## GitHub Pages

Comportamiento del flujo de trabajo (*pipeline*):

- Descarga los exámenes actualizados desde `rgdan/examenes-anteriores-itcr-archivos`.
- Regenera el archivo `index.json`.
- Valida la estructura de los archivos y sus nomenclaturas.
- Despliega el sitio estático final en GitHub Pages.