Este documento define las convenciones para carpetas, archivos PDF y metadatos (`metadata.json`) dentro del repositorio de archivos:
- https://github.com/rgdan/examenes-anteriores-itcr-archivos

---

## Estructura de Archivos

Todos los archivos PDF deben organizarse estrictamente bajo una de las siguientes jerarquías:

- `exams/<escuela>/<materia>/<nombre_archivo>.pdf`
- `exams/<escuela>/<materia>/<profesor>/<nombre_archivo>.pdf`

---

## Convención de Carpetas

Los nombres de las carpetas para escuelas, materias y profesores deben usar el formato **snake_case en minúsculas**.

**Reglas:**
- Use únicamente letras minúsculas (sin tildes) y números.
- Separe las palabras exclusivamente con un guion bajo (`_`).

**Ejemplos:**
- **Escuela:** `matematica`, `fisica`
- **Materia:** `calculo_diferencial_e_integral`, `fisica_1`
- **Profesor:** `john_doe`

---

## Formato del Nombre del PDF

El nombre de cada archivo PDF debe seguir estrictamente este patrón:

`[TIPO][NUM]_[SEMESTRE]_[ANO]_[TIPO_DOC][EXTRA].pdf`

| Segmento | Descripción | Valores posibles |
| :--- | :--- | :--- |
| **TIPO** | Categoría del examen | `P` (Parcial), `RP` (Reposición), `S` (Suficiencia) |
| **NUM** | Número de parcial | `1`, `2`, `3`, etc. *(Aplica solo para tipo P)* |
| **SEMESTRE** | Periodo académico | `IS`, `IIS` |
| **ANO** | Año de 4 dígitos | `2024`, `2025`, etc. |
| **TIPO_DOC** | Naturaleza del documento | `E` (Enunciado), `S` (Solución) |
| **EXTRA** | Parámetro opcional | `_E` (Examen Extraordinario) |
| **EXTRA** | Parámetro opcional | `V2`, `V3`, etc. (Variaciones del examen) |

**Ejemplos:**
- `exams/matematica/calculo_diferencial_e_integral/P1_IS_2026_E.pdf`
- `exams/matematica/calculo_diferencial_e_integral/RP_IIS_2026_S.pdf`
- `exams/fisica/fisica_1/S_IS_2026_E.pdf`
- `exams/matematica/calculo_y_algebra_lineal/P1_IS_2026_E_E.pdf`
- `exams/matematica/matematica_general/P2_IIS_2019_E_E_V2.pdf`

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
  "properSpelling": "Física 1",
  "courseCode": "FI1101",
  "creditAmount": 3,
  "isCoordinated": true,
  "isDefunct": false
}
```

* **Campos:**
  * `properSpelling`: Nombre oficial de la materia para mostrar en la interfaz.
  * `courseCode`: Código oficial del curso (ej. `"FI1101"`).
  * `creditAmount`: Número entero que indica la cantidad de créditos de la materia.
  * `isCoordinated`: Valor booleano (`true`/`false`). 
    * Si es `true`, la materia es de cátedra y los PDFs se guardan directamente en la carpeta de la materia.
    * Si es `false`, la materia no es de cátedra y los PDFs se deben organizar en subcarpetas por profesor.
  * `isDefunct`: Valor booleano (`true`/`false`). 
    * Si es `true`, la materia ya no se puede matricular.
    * Si es `false`, la materia todavía está disponible..

---

## Notas Importantes

- Un archivo `metadata.json` con formato inválido causará fallas en la generación del índice general (`index.json`).
- Si una carpeta no posee su respectivo `metadata.json`, la aplicación mostrará el nombre de la carpeta como alternativa de respaldo.