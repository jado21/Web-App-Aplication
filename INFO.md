#WEB APP APPLICATION - RUA
Objective : Develop an enviroment to help leaders of each area to manage its members more efficiently.

This web app application - It is not completely following a unique methodology of software development. We are mixing Scrum + Waterfall to develop this system.

##PLANIFICATION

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

##DESIGN

Estilo Arquitectónico (Macro): 
Cliente-Servidor (3 capas lógicas) desplegado como Monolito Modular en un único nodo en Oracle Cloud Infrastructure (OCI). [PROVISIONAL]

Arquitectura Interna (Frontend - Angular): 
Basada en Componentes (Component-Based) con separación en capas mediante Servicios e Inyección de Dependencias, organizada por funcionalidades (Feature-based) y protegida por Guards de rol (Miembro, Responsable, Coordinador, Coordinador General).

Stack Tecnologico:
- FRONTEND : Angular
- BACKEND : FastAPI (Python)
- DATABASE : SQLite

##DEVELOPMENT




##TESTING




##DEPLOYMENT




##MAINTENANCE