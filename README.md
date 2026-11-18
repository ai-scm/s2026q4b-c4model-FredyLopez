# DailyHub

## 1. Descripción del proyecto

**DailyHub** es una solución integrada con Microsoft Teams que permite automatizar el seguimiento de los Daily Scrum de los equipos de Acme Corp.

Su objetivo es centralizar la recepción de los reportes diarios, identificar incumplimientos y detectar situaciones recurrentes que puedan requerir la atención del Scrum Master, utilizando Microsoft Teams como canal principal de comunicación.

## 2. Problema y necesidad de negocio

Actualmente, el seguimiento de los Daily Scrum puede depender de mensajes manuales, recordatorios y revisiones individuales por parte del Scrum Master. Esto dificulta identificar oportunamente quién no ha reportado, cuáles son los impedimentos del equipo y qué situaciones se repiten durante varios días.

DailyHub busca reducir ese esfuerzo operativo, mejorar la visibilidad del estado de los equipos y facilitar la identificación temprana de posibles problemas.

## 3. Solución propuesta

DailyHub se integra con Microsoft Teams para enviar notificaciones privadas a los integrantes y permitirles registrar diariamente sus respuestas mediante formularios interactivos (Adaptive Cards).

Cada integrante debe responder tres preguntas:

1. ¿Qué has realizado desde el último Daily?
2. ¿Qué planeas realizar?
3. ¿Tienes algún impedimento?

Una vez recibidas las respuestas, el sistema las almacena, evalúa el cumplimiento y genera reportes que publica en el canal de Teams correspondiente.

### Funcionalidades principales

- **Notificaciones diarias:** envía recordatorios privados a los integrantes para completar su Daily.
- **Registro de respuestas:** recibe y almacena las respuestas a las tres preguntas establecidas.
- **Seguimiento de cumplimiento:** identifica a los integrantes que no han registrado su reporte dentro del periodo definido.
- **Detección de temáticas recurrentes:** identifica cuando un integrante reporta una misma temática durante tres dailies consecutivos y genera una alerta para revisión del Scrum Master.
- **Publicación de reportes:** consolida la información y publica los resultados en el canal de Teams del equipo.
- **Consulta de seguimiento:** permite al Scrum Master revisar el cumplimiento y las alertas generadas.

## 4. Alcance de la propuesta

La solución contempla la automatización del registro y seguimiento de los Daily Scrum, la detección de incumplimientos y la generación de reportes y alertas.

No se contempla inicialmente el desarrollo de una plataforma web independiente, análisis avanzado de sentimientos ni integraciones con herramientas externas de gestión de proyectos. Estas capacidades podrían considerarse en futuras versiones.

## 5. Arquitectura propuesta

La solución utiliza las siguientes tecnologías:

| Elemento                  | Tecnología           | Responsabilidad                                    |
| ------------------------- | -------------------- | -------------------------------------------------- |
| Integración con usuarios  | Microsoft Teams      | Interfaz de interacción y comunicación.            |
| Formularios interactivos  | Adaptive Cards       | Captura de las respuestas del Daily.               |
| Backend                   | NestJS + TypeScript  | Lógica de negocio y exposición de API.             |
| Tareas programadas        | Node.js + TypeScript | Envío de notificaciones y revisiones periódicas.   |
| Base de datos             | PostgreSQL           | Almacenamiento de equipos, integrantes y reportes. |
| Identidad                 | Microsoft Entra ID   | Autenticación corporativa.                         |
| Integración con Microsoft | Microsoft Graph      | Comunicación con Teams y publicación de mensajes.  |

### Justificación de la estructura arquitectónica

La solución se estructura como un **monolito modular utilizando NestJS y TypeScript**, ya que el alcance funcional de DailyHub no requiere inicialmente la complejidad operativa de una arquitectura de microservicios. Esta decisión permite mantener una implementación sencilla y centralizada, pero con responsabilidades separadas en módulos como gestión de equipos, recepción de reportes, notificaciones, seguimiento de cumplimiento y detección de temáticas recurrentes. De esta manera, el sistema resulta más fácil de desarrollar, probar y mantener, sin perder la posibilidad de evolucionar posteriormente.

Se contempla un **Scheduler Worker** independiente para ejecutar las tareas programadas, como el envío de recordatorios y las revisiones de cumplimiento, mientras que la API gestiona las interacciones provenientes de Microsoft Teams. Ambos procesos comparten los módulos y la lógica de negocio, y utilizan PostgreSQL como almacenamiento central. Microsoft Teams se mantiene como canal de interacción para los integrantes y Scrum Masters, mientras que Microsoft Entra ID proporciona la autenticación corporativa. Esta estructura aprovecha las herramientas existentes en Acme Corp y evita introducir una plataforma adicional para los usuarios.

## 6. Modelado de arquitectura con C4

Para representar la arquitectura se utiliza el modelo C4, que permite describir un sistema desde diferentes niveles de abstracción. En este ejercicio se desarrollan los tres primeros niveles: Contexto, Contenedores y Componentes.

Los diagramas se encuentran en el archivo de diagrams.net incluido en el repositorio.

### 6.1 C1 — Diagrama de contexto

El diagrama de contexto representa el sistema desde una perspectiva general. Permite identificar el sistema que se está diseñando, las personas que interactúan con él y los sistemas externos con los que se relaciona.

Para DailyHub se identifican los siguientes elementos:

**Personas:**

- Integrante del equipo Scrum: recibe las notificaciones y envía sus reportes diarios.
- Scrum Master: consulta el estado de cumplimiento y las alertas generadas.

**Sistema principal:**

- DailyHub: administra el proceso de recopilación y seguimiento de los Dailies.

**Sistemas externos:**

- Microsoft Teams: plataforma de interacción y publicación de reportes.
- Microsoft Entra ID: servicio de identidad corporativa.

Este nivel permite comprender el propósito del sistema y sus límites, sin entrar todavía en detalles de implementación.

### 6.2 C2 — Diagrama de contenedores

El diagrama de contenedores muestra cómo se organiza internamente el sistema desde una perspectiva de alto nivel. En este nivel se identifican las principales unidades ejecutables o de almacenamiento, sus responsabilidades y las tecnologías propuestas.

Los contenedores definidos son:

| Contenedor       | Tecnología                           | Responsabilidad                                           |
| ---------------- | ------------------------------------ | --------------------------------------------------------- |
| Teams App        | Microsoft Teams App / Adaptive Cards | Presentar la interfaz de interacción con los usuarios.    |
| DailyHub API     | NestJS + TypeScript                  | Procesar las solicitudes y ejecutar la lógica de negocio. |
| Scheduler Worker | Node.js + TypeScript                 | Ejecutar notificaciones y tareas programadas.             |
| Database         | PostgreSQL                           | Almacenar equipos, usuarios, reportes e historial.        |

También se representan los sistemas externos Microsoft Teams / Microsoft Graph y Microsoft Entra ID.

La API y el Scheduler Worker forman parte de una misma solución lógica y pueden compartir los módulos de negocio. Se separan como procesos para distinguir las solicitudes de los usuarios de las tareas que deben ejecutarse automáticamente.

### 6.3 C3 — Diagrama de componentes

El diagrama de componentes amplía uno de los contenedores para mostrar cómo está organizado internamente. Para este ejercicio se amplía el contenedor **DailyHub API**.

Se proponen los siguientes componentes:

| Componente                     | Responsabilidad                                                      |
| ------------------------------ | -------------------------------------------------------------------- |
| Teams Integration Controller   | Recibir y gestionar las interacciones provenientes de Teams.         |
| Authentication & Authorization | Gestionar la validación de identidad y permisos.                     |
| Team Management                | Administrar equipos e integrantes.                                   |
| Daily Report Service           | Registrar y consultar los reportes diarios.                          |
| Notification Service           | Gestionar el envío de notificaciones.                                |
| Compliance Monitoring          | Revisar el cumplimiento de los reportes.                             |
| Topic Detection                | Identificar temáticas repetitivas durante tres dailies consecutivos. |
| Report Publication             | Preparar y publicar los reportes en los canales de Teams.            |

Estos componentes representan responsabilidades lógicas dentro del backend. No implican que cada uno sea un servicio independiente o un microservicio.

Este nivel permite visualizar cómo se distribuye la lógica interna y cómo colaboran los componentes para cumplir las funcionalidades del sistema.

## 7. Consideraciones y supuestos

- Cada integrante pertenece a un equipo de trabajo previamente configurado.
- Los reportes se registran diariamente dentro de un periodo establecido.
- Los recordatorios y las revisiones de cumplimiento se ejecutan automáticamente.
- La detección de temáticas recurrentes genera alertas para revisión humana; no determina por sí sola que exista un impedimento.
- La autenticación utiliza la identidad corporativa administrada por Microsoft Entra ID.
- La solución se plantea inicialmente como una arquitectura sencilla, modular y escalable según las necesidades futuras.

## 9. Conclusión

DailyHub propone una solución sencilla para mejorar el seguimiento de las reuniones diarias de los equipos Scrum de Acme Corp, aprovechando Microsoft Teams como plataforma de interacción y automatizando actividades que normalmente requieren seguimiento manual.

El modelo C4 permite representar la solución desde su contexto general hasta la organización interna del backend, dejando una base arquitectónica clara para una futura implementación. La elección de un monolito modular con NestJS, TypeScript y PostgreSQL busca mantener un equilibrio entre organización, facilidad de desarrollo y posibilidad de evolución.
