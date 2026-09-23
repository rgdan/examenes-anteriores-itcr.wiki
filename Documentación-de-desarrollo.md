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
Por ejemplo, puede utilizar npx para levantar el entorno:

```bash
npx serve .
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

---

## Diagrama de funcionamiento

```mermaid
flowchart TD
    %% Estilos
    classDef actor fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b
    classDef app fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#4a148c
    classDef cicd fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
    classDef hosting fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20

    %% Capa de Usuario
    estudiante["Estudiante"]:::actor

    %% Aplicaciones de Cliente
    subgraph ClientApps ["Aplicaciones de Cliente"]
        renombrador["Aplicación para Renombrar Exámenes"]:::app
        app_web["Aplicación Web"]:::app
    end

    %% Almacenamiento y Automatización
    subgraph Pipeline ["Almacenamiento y Canalización de Construcción"]
        repositorio[("Repositorio de Archivos de Exámenes")]:::cicd
        gh_actions["GitHub Actions"]:::cicd
        generador_indice["Generador de Índice de Exámenes"]:::cicd
    end

    %% Despliegue y Alojamiento
    subgraph Hosting ["Despliegue y Alojamiento"]
        gh_pages["GitHub Pages"]:::hosting
    end

    %% Flujos e Interacciones
    estudiante -->|Gestiona archivos de exámenes mediante| renombrador
    renombrador -->|Administra copias locales de archivos desde| repositorio
    
    gh_actions -->|Obtiene archivos de exámenes de| repositorio
    gh_actions -->|Activa y ejecuta| generador_indice
    generador_indice -->|Genera index.json para| app_web
    
    gh_actions -->|Despliega la aplicación web en| gh_pages
    app_web -.->|Está alojada en| gh_pages
    
    estudiante -->|Consulta exámenes anteriores usando| app_web
```