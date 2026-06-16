# Cómo Contribuir

¡Gracias por tu interés en colaborar con **Exámenes Anteriores ITCR**! Las contribuciones de la comunidad son las que hacen posible este proyecto.

Para mantener el sitio web ordenado, rápido y fácil de usar, seguimos una serie de convenciones y un flujo de trabajo específico.

---

## Flujo de Trabajo para Contribuir

Los exámenes y sus metadatos **no se suben a este repositorio**, sino al repositorio dedicado a los archivos:
**[Repositorio de Archivos (examenes-anteriores-itcr-archivos)](https://github.com/rgdan/examenes-anteriores-itcr-archivos)**

Sigue estos pasos simplificados para realizar tu aporte:

### 1. Consultar las Normas y Convenciones
Antes de nombrar o subir cualquier archivo, es **fundamental** que revises las reglas de nomenclatura y convenciones. Esto asegura que el script generador de la web pueda procesar tus archivos correctamente.
**[Nomenclatura y Convenciones](https://github.com/rgdan/examenes-anteriores-itcr/wiki/Nomenclatura-y-Convenciones)**

### 2. Hacer un Fork del Repositorio de Archivos
Ve a [examenes-anteriores-itcr-archivos](https://github.com/rgdan/examenes-anteriores-itcr-archivos) y haz clic en el botón **Fork** (en la esquina superior derecha) para crear una copia del repositorio en tu cuenta de GitHub.

### 3. Clonar tu Fork
Clona tu propio fork (reemplaza `[TU_USUARIO]` con tu nombre de usuario de GitHub) en tu máquina local:

```bash
git clone https://github.com/[TU_USUARIO]/examenes-anteriores-itcr-archivos.git
cd examenes-anteriores-itcr-archivos
```

### 4. Agregar los PDFs y Metadatos Localmente
* Coloca los archivos PDF en la carpeta correspondiente según la escuela y materia.
* Actualiza o crea el archivo de metadatos siguiendo la estructura definida en la guía de nomenclatura.

### 5. Confirmar y Subir los Cambios
Haz commit de tus cambios y súbelos directamente a la rama principal (`main`) de tu fork:

```bash
git add .
git commit -m "Añadir exámenes de [Nombre de Materia] - [Año]"
git push origin main
```

### 6. Abrir un Pull Request
Ve a la página de tu fork en GitHub y haz clic en **Contribute** -> **Open Pull Request** para proponer tus cambios al repositorio original.

---

> [!WARNING]
> **Aviso Importante**
> Por favor, asegúrate de respetar la privacidad y discreción de los profesores. Evita subir material que haya sido explícitamente catalogado como privado o confidencial por las cátedras.
