# 📋 Especificación Funcional

## 1. Resumen del Proyecto
Desarrollar un módulo (`odoo_academy`) para gestionar una escuela, permitiendo administrar Cursos y Estudiantes, sus inscripciones y validaciones demográficas básicas.

## 2. Requerimientos Funcionales (RF)

| ID | Módulo | Requerimiento | Descripción |
| :--- | :--- | :--- | :--- |
| **RF-01** | Cursos | **Gestión de Catálogo** | Crear cursos con Título, Descripción, Nivel (Básico/Intermedio/Avanzado) y Fecha de inicio. |
| **RF-02** | Cursos | **Estado del Curso** | Capacidad de Archivar (Soft Delete) cursos antiguos mediante un campo booleano `active`. |
| **RF-03** | Estudiantes | **Expediente** | Registro de estudiantes con Nombre, Género y Fecha de Nacimiento. |
| **RF-04** | Estudiantes | **Cálculo de Edad** | El sistema debe calcular automáticamente la edad en años basándose en la fecha de nacimiento. |
| **RF-05** | Inscripciones | **Relación N:M** | Un estudiante puede estar en varios cursos y un curso tener varios estudiantes. |
| **RF-06** | Calidad | **Validación de Edad** | **Constraint:** El sistema impide registrar estudiantes menores de 10 años. |
| **RF-07** | UX | **Alertas Interactivas** | **Onchange:** Al seleccionar nivel "Avanzado", el sistema muestra una alerta sugiriendo revisar requisitos. |

## 3. Alcance (Scope)
*   **Incluye:** Backend (Python), Vistas (XML), Seguridad (CSV).
*   **No Incluye:** Portal web, Facturación, Profesores.