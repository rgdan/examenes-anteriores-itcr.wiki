# Convenciones de Nomenclatura y Estructura

Este documento define las convenciones para carpetas, archivos PDF y metadatos (`metadata.json`) dentro del repositorio de archivos:
- **Repositorio de archivos:** https://github.com/rgdan/examenes-anteriores-itcr-archivos
- **Herramienta de organización:** [examenes-anteriores-itcr-organizador](https://github.com/rgdan/examenes-anteriores-itcr-organizador)

---

## Formato del Nombre del PDF

El nombre de cada archivo PDF debe seguir strictly este patrón:

`[TIPO][NUM]_[SEMESTRE]_[ANO]_[TIPO_DOC][EXTRA].pdf`

| Segmento | Descripción | Valores posibles |
| :--- | :--- | :--- |
| **TIPO** | Categoría del examen | `P` (Parcial), `RP` (Reposición), `S` (Suficiencia) |
| **NUM** | Número de parcial | `1`, `2`, `3`, etc. *(Aplica solo para tipo P)* |
| **SEMESTRE** | Periodo académico | `IS` (I Semestre), `IIS` (II Semestre), `V` (Verano) |
| **ANO** | Año de 4 dígitos | `2024`, `2025`, etc. |
| **TIPO_DOC** | Naturaleza del documento | `E` (Enunciado), `S` (Solución) |
| **EXTRA** | Parámetro opcional | `_E` (Examen Extraordinario) |
| **EXTRA** | Parámetro opcional | `_V2`, `_V3`, etc. (Variaciones del examen) |

> [!IMPORTANT]
> - Si un archivo utiliza el código de semestre `V`, **debe** ubicarse dentro de la carpeta `verano/`.
> - Si un archivo está ubicado dentro de `verano/`, su código de semestre en el nombre **debe ser `V`**.

**Ejemplos:**
- `exams/matematica/calculo_diferencial_e_integral/P1_IS_2026_E.pdf`
- `exams/matematica/calculo_diferencial_e_integral/RP_IIS_2026_S.pdf`
- `exams/fisica/fisica_1/S_IS_2026_E.pdf`
- `exams/matematica/calculo_y_algebra_lineal/P1_IS_2026_E_E.pdf`
- `exams/matematica/matematica_general/P2_IIS_2019_E_E_V2.pdf`
- `exams/matematica/calculo_diferencial_e_integral/verano/P1_V_2026_E.pdf` *(Verano general)*
- `exams/matematica/calculo_diferencial_e_integral/verano/john_doe/P1_V_2026_E.pdf` *(Verano por profesor)*

---

## Estructura de Archivos

Todos los archivos PDF deben organizarse estrictamente bajo una de las siguientes jerarquías:

- **Exámenes de Semestres Regulares (I / II Semestre):**
  - `exams/<escuela>/<materia>/<nombre_archivo>.pdf` *(Materias coordinadas / `isCoordinated: true`)*
  - `exams/<escuela>/<materia>/<profesor>/<nombre_archivo>.pdf` *(Materias no coordinadas / `isCoordinated: false`)*

- **Exámenes de Verano (Semestre de Verano / Periodo Especial):**
  - `exams/<escuela>/<materia>/verano/<nombre_archivo>.pdf` *(Verano general / profesor no especificado)*
  - `exams/<escuela>/<materia>/verano/<profesor>/<nombre_archivo>.pdf` *(Verano con profesor específico)*

> [!NOTE]
> En el periodo de Verano, los exámenes no son coordinados aunque la materia tenga `isCoordinated: true`. Por ello, la subcarpeta `verano/` permite opcionalmente indicar el profesor mediante `verano/<profesor>/`.

---

## Convención de Carpetas

Los nombres de las carpetas para escuelas, materias y profesores deben usar el formato **snake_case en minúsculas**.

**Reglas:**
- Use únicamente letras minúsculas (sin tildes) y números.
- Separe las palabras exclusivamente con un guion bajo (`_`).
- La carpeta `verano` es una palabra reservada utilizada exclusivamente para los exámenes del periodo de Verano.

**Ejemplos:**
- **Escuela:** `matematica`, `fisica`
- **Materia:** `calculo_diferencial_e_integral`, `fisica_1`
- **Profesor:** `john_doe`
- **Carpeta reservada de verano:** `verano`

---

## Archivos de Metadatos (metadata.json)

Cada archivo de configuración debe llamarse exactamente `metadata.json`.

### 1. Metadatos de Escuela
* **Ubicación:** `exams/<escuela>/metadata.json`

```json
{
  "properSpelling": "Física",
  "informationBlurb": ""
}
```

* **Campos:**
  * `properSpelling`: Nombre oficial con ortografía correcta para mostrar en la interfaz en lugar del nombre de la carpeta.
  * `informationBlurb`: Texto informativo corto que se muestra sobre las materias de la escuela (puede dejarse vacío `""`).

### 2. Metadatos de Materia

* **Ubicación:** `exams/<escuela>/<materia>/metadata.json`

```json
{
  "properSpelling": "Álgebra Lineal para Computación",
  "courseCode": "MA2405",
  "successorCourseCode": "MA1103",
  "creditAmount": 4,
  "isCoordinated": true,
  "isDefunct": true
}
```

* **Campos:**
  * `properSpelling`: Nombre oficial de la materia para mostrar en la interfaz.
  * `courseCode`: Código del curso (ej. `"FI1101"`).
  * `successorCourseCode`: Código del curso sucesor, en caso de existir.
  * `creditAmount`: Número entero que indica la cantidad de créditos de la materia.
  * `isCoordinated`: Valor booleano (`true`/`false`). 
    * Si es `true`, la materia es de cátedra y los PDFs de semestres regulares (`IS`/`IIS`) se guardan directamente en la carpeta de la materia.
    * Si es `false`, la materia no es de cátedra y los PDFs de semestres regulares se deben organizar en subcarpetas por profesor.
    * *(Nota: Los exámenes de Verano se rigen por la estructura `verano/` independientemente del valor de `isCoordinated`).*
  * `isDefunct`: Valor booleano (`true`/`false`). 
    * Si es `true`, la materia ya no se puede matricular.
    * Si es `false`, la materia todavía está disponible.

---

## Notas Importantes

- Un archivo `metadata.json` con formato inválido causará fallas en la generación del índice general (`index.json`).
- Si una carpeta no posee su respectivo `metadata.json`, la aplicación mostrará el nombre de la carpeta como alternativa de respaldo.
- El generador de índices validará que la profundidad de carpetas y los códigos del nombre del archivo coincidan (`V` únicamente dentro de `verano/`).
