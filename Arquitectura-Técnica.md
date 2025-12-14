# 🛠️ Arquitectura Técnica

## 1. Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    ACADEMY_COURSE ||--o{ ACADEMY_STUDENT : "Inscripción (N:M)"
    
    ACADEMY_COURSE {
        int id PK
        string name
        text description
        selection level
        boolean active
        date session_date
        many2many student_ids
    }

    ACADEMY_STUDENT {
        int id PK
        string name
        date birth_date
        int age "Computed"
        selection gender
        many2many course_ids
    }
```

## 2. Diccionario de Datos

Detalle técnico de los modelos y campos implementados en el sistema.

### 📘 Modelo: `academy.course`
**Descripción:** Almacena la información del catálogo de cursos disponibles.

| Campo Técnico | Tipo de Dato | Descripción Funcional |
| :--- | :--- | :--- |
| `name` | `Char` | Título principal del curso. |
| `description` | `Text` | Resumen detallado del contenido y temario. |
| `level` | `Selection` | Nivel de dificultad (Básico, Intermedio, Avanzado). |
| `active` | `Boolean` | Indica si el curso está visible o archivado (Soft Delete). |
| `session_date` | `Date` | Fecha programada para el inicio de clases. |
| `student_ids` | `Many2many` | Lista de estudiantes matriculados en el curso. |

### 👤 Modelo: `academy.student`
**Descripción:** Almacena la ficha de los estudiantes y su información demográfica.

| Campo Técnico | Tipo de Dato | Descripción Funcional |
| :--- | :--- | :--- |
| `name` | `Char` | Nombre y apellido del estudiante. |
| `birth_date` | `Date` | Fecha de nacimiento (base para el cálculo de edad). |
| `age` | `Integer` | Edad actual calculada automáticamente (solo lectura). |
| `gender` | `Selection` | Género del estudiante (Masculino, Femenino, Otro). |
| `course_ids` | `Many2many` | Historial de cursos en los que está inscrito el alumno. |

## 3. Seguridad

*   **Grupos de Acceso:** La seguridad se gestiona a nivel del grupo `base.group_user` (Usuario Interno de Odoo).
*   **Reglas ACL:** El archivo `ir.model.access.csv` está configurado para otorgar permisos completos (**C**reate, **R**ead, **U**pdate, **D**elete) (1,1,1,1) a los usuarios internos sobre ambos modelos:
    *   `access_academy_course`: Acceso total a Cursos.
    *   `access_academy_student`: Acceso total a Estudiantes.