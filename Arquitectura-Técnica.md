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