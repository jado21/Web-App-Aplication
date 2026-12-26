# WEB APP APPLICATION - RUA
Objective : Develop an enviroment to help leaders of each area to manage its members more efficiently.

This web app application - It is not completely following a unique methodology of software development. We are mixing Scrum + Waterfall to develop this system.

## PLANIFICATION

Areas : 
- Proyectos
- Relaciones Publicas
- Gestion Integral
- Finanzas y Logistica
- Comunicaciones y Marketing

Roles :
Existen multiples perfiles dentro de la organizacion
- Miembro (Individuo perteneciente a un area)
- Responsable (Rol opcional para los eventos donde los coordinadores no puedan asistir o se necesiten mayor cantidad de responsables)
- Coordinador / Subcoordinador
- Coordinador General /Subcoordinador General 

A continuacion necesitaremos saber que funciones son impresencibles para el correcto desempeño de la organización
Necesidades :
- Controlar la asistencia de los miembros a reuniones
    |
    |-->Reuniones para las areas (Avisar a los miembros del area en especifico)
    |-->Reuniones para mesa directiva (Avisar a los coordinadores y subcoordinadores)
    |-->Reuniones generales (Avisar a todos los miembros, sin exclusion)

- Controlar la asistencia de los miembros a las distintas actividades
    |
    |-->Problema Central : Se escriben los nombres en whatsapp, problemas de redaccion y perdida de tiempo. No hay manejo       
        eficiente de lo que no asistieron

- Mapeo de inasistencias a las distintas actividades y reuniones , ademas de incluir un sistema de alerta temprana , en primer lugar para los responsables de cada area, luego advertencia al miembro. Finalmente una opcion para el coordinador de area para cuanto un miembro exceda las oportunidades de faltas o inactividad enviar un notifacion a los coordinadores generales de la posible expulsion [SUSPENDIDO]

- Otorgar horas de actividad por evento y reuniones , ademas de otras actividades independientes que los miembros voluntariamente opten por realizar

- Calcular el numero total de horas realizadas en el año y considerando 1/5 del total de actividades tener el margen para la emision del certificado, identificar que miembros les corresponde la oportunidad de emitirlos [SUSPENDIDO]

- Una especie de calendario para programar las distintas activades que se van a realizar y avisar a los miembros

- Generar documentos (Actas de reuniones y otros tipos de documento) necesarios de forma automatica para la entrega a la entidad encargada para certificar las horas [SUSPENDIDO]

- Un coordinador debe tener la capacidad de subir Tareas que pueden realizar los miembros de la organizacion en general o por area puedan suscribirse [AGREGADO]

- Considera una pestaña de PANEL (Informacion general) , ACTIVIDADES (Cuenta con un aparatado de Tareas) [AGREGADO]

## DESIGN

Estilo Arquitectónico (Macro): 
Cliente-Servidor (3 capas lógicas) desplegado como Monolito Modular en un único nodo en Oracle Cloud Infrastructure (OCI). [PROVISIONAL]

Arquitectura Interna (Frontend - Angular): 
Basada en Componentes (Component-Based) con separación en capas mediante Servicios e Inyección de Dependencias, organizada por funcionalidades (Feature-based) y protegida por Guards de rol (Miembro, Responsable, Coordinador, Coordinador General).

Stack Tecnologico:
- FRONTEND : Angular
- BACKEND : FastAPI (Python)
- DATABASE : SQLite

Diseño de Datos (PostgreSQL):

Diagrama Entidad-Relación (ERD)

```mermaid
erDiagram
    Areas ||--o{ Usuario : "pertenece a"
    Cargo ||--o{ Usuario : "tiene"
    Estado ||--o{ Usuario : "estado actual"
    Areas ||--o{ Actividades : "organiza (opcional)"
    Tipo_actividad ||--o{ Actividades : "clasifica"
    Tipo_actividad ||--o{ Sub_Actividades : "clasifica (opcional)"
    Actividades ||--o{ Sub_Actividades : "se divide en"
    Actividades ||--o{ Responsables : "asignado a"
    Usuario ||--o{ Responsables : "es responsable de"
    Actividades ||--o{ Participacion : "registra"
    Sub_Actividades ||--o{ Participacion : "registra (opcional)"
    Usuario ||--o{ Participacion : "participa en"
    Usuario ||--o{ Horas_Independientes : "recibe"

    Areas {
        int id_area PK
        varchar nombre UK
    }

    Cargo {
        int id_cargo PK
        varchar nombre UK
        int nivel_jerarquia
    }

    Estado {
        int id_estado PK
        varchar nombre UK
    }

    Usuario {
        int id_usuario PK
        varchar nombre
        varchar apellido
        varchar correo UK
        varchar password_hash
        date fecha_inscripcion
        int id_area FK "Nullable (Coord. General)"
        int id_cargo FK
        int id_estado FK
    }

    Tipo_actividad {
        int id_tipo_actividad PK
        varchar nombre UK
    }

    Actividades {
        int id_actividad PK
        varchar nombre
        text descripcion
        timestamp fecha_inicio
        timestamp fecha_fin
        int participantes_necesarios "Nullable"
        numeric horas
        varchar enlace_o_lugar "Nullable"
        enum estado "PROGRAMADA | EN_CURSO | FINALIZADA | CANCELADA"
        int id_tipo_actividad FK
        int id_area FK "Nullable (General)"
        int creado_por FK
    }

    Sub_Actividades {
        int id_sub_actividad PK
        int id_actividad FK
        int id_tipo_actividad FK "Nullable"
        varchar nombre
        text descripcion
        timestamp fecha_limite "Nullable"
        numeric horas
    }

    Responsables {
        int id_actividad PK, FK
        int id_usuario PK, FK
    }

    Participacion {
        int id_participacion PK
        int id_usuario FK
        int id_actividad FK
        int id_sub_actividad FK "Nullable"
        enum estado_asistencia "Completa | Pendiente | Justificada | Inasistencia | Sin participacion"
        numeric horas_otorgadas
        int registrado_por FK "Nullable"
        timestamp registrado_en
    }

    Horas_Independientes {
        int id_hora_indep PK
        int id_usuario FK
        text motivo_descripcion
        numeric horas
        date fecha
        int aprobado_por FK
    }
```


## DEVELOPMENT




## TESTING




## DEPLOYMENT




## MAINTENANCE