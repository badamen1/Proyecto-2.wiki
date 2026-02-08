# Sección 1. Generalidades del Proyecto

## Descripción del problema y su solución software

Los laboratorios clínicos tienen un rol crucial en la asistencia al diagnóstico médico, ya que realizan pruebas clínicas y proporcionan los resultados a los pacientes de manera oportuna. No obstante, en numerosos laboratorios pequeños y medianos, los procedimientos de gestión de pacientes, recolección de muestras, registro de resultados y emisión de informes se efectúan por partes, utilizando herramientas manuales o sistemas con poca integración.

Actualmente, el laboratorio clínico tiene problemas para centralizar los datos de los pacientes, sus pruebas y resultados. Esto causa que se retrase la consulta de los resultados, que se dependa del contacto presencial o telefónico y que la experiencia del paciente sea restringida. Además, el control del historial clínico, la programación eficaz de citas y la comunicación precisa entre los pacientes y el personal del laboratorio resultan difíciles debido a la falta de una plataforma digital unificada.

Para abordar este problema, se sugiere crear una aplicación web para la gestión integral de un laboratorio clínico, diseñada como un producto mínimo viable (MVP). Esta solución de software posibilitará la centralización de los procesos fundamentales del laboratorio, mejorando el funcionamiento interno y la experiencia del paciente.

La aplicación web permitirá:
- Registrar y administrar pacientes, órdenes médicas y exámenes clínicos desde una única plataforma.
- Gestionar la toma de muestras y el ingreso de resultados por parte del personal del laboratorio.
- Publicar los resultados clínicos de forma segura para su consulta por parte del paciente.
- Permitir al paciente consultar, descargar y generar informes en formato digital.
- Facilitar el agendamiento de citas mediante flujos guiados y redirección a sistemas externos.
- Integrar un chat asistido que ayude a los pacientes a comprender los servicios ofrecidos y la preparación para sus exámenes.

---

## Personas y roles del proyecto

| Nombre del integrante | Correo institucional | Foto | Rol en el proyecto |
|----------------------|---------------------|------|-------------------|
|Jesús David Gómez Ávila|jdgomeza3@eafit.edu.co|![Foto de perfil](https://github.com/user-attachments/assets/17b6de48-8d05-4769-872a-e7b33ac0be46)|Frontend developer/Tester|
|Bayron David Mena Rodriguez|bdmenar@eafit.edu.co|      |Backend/Scrum

---

## Público objetivo y contexto

La Aplicación Web del Laboratorio Clínico es el sistema central que recibe, procesa y distribuye la información relacionada con pacientes, muestras y resultados de exámenes.

<img width="1019" height="533" alt="image" src="https://github.com/user-attachments/assets/416e8857-da39-4e99-aedd-ae6da4a8a468" />

Link diagrama: https://miro.com/app/board/uXjVGElbzGU=/

El auxiliar de enfermería interactúa con la aplicación registrando la toma de muestras. Esta información es enviada al sistema para dejar constancia de que la muestra fue recolectada correctamente, permitiendo su posterior procesamiento y seguimiento dentro del laboratorio.

El bacteriólogo se comunica con la aplicación ingresando los resultados de los exámenes clínicos. Estos resultados son cargados al sistema una vez finalizados los análisis de laboratorio, quedando almacenados y disponibles para su consulta.

El paciente interactúa con la aplicación web para consultar sus resultados clínicos y realizar el agendamiento de citas. Una vez los resultados han sido ingresados y validados por el bacteriólogo, la aplicación genera y envía el informe de resultados al paciente, permitiéndole acceder a su información de manera segura.

---

## Descripción del proceso de interacción

Se presenta una descripción clara de cómo **cada tipo de usuario** interactúa con el sistema.  
Esta descripción puede realizarse de forma:

- Textual, explicando paso a paso las acciones del usuario, o  
- Mediante un **diagrama de flujo**, que represente gráficamente la interacción.

Debe quedar claro qué acciones puede realizar cada usuario y cómo el sistema responde ante ellas.

---

## Glosario de términos

En este apartado se listan y definen los conceptos, términos o expresiones técnicas propias del dominio del problema, con el fin de facilitar la comprensión del documento.

| Término | Definición |
|---------|------------|
| **Toma de Muestra** | Proceso físico mediante el cual se obtiene la muestra biológica del paciente (sangre, orina, etc.) para su posterior análisis en el laboratorio. |
| **Examen Cualitativo** | Tipo de examen clínico cuyo resultado se expresa de forma descriptiva (ej: positivo/negativo, reactivo/no reactivo, presente/ausente). |
| **Examen Cuantitativo** | Tipo de examen clínico cuyo resultado se expresa como un valor numérico, acompañado de un rango de referencia para su interpretación. |
| **Tipo de Muestra** | Material biológico específico requerido para realizar un examen clínico (ej: sangre total, suero, plasma, orina de 24h, heces, saliva). |
| **Ayuno Clínico** | Periodo de tiempo (normalmente entre 8 y 12 horas) durante el cual el paciente debe abstenerse de ingerir alimentos sólidos o líquidos (excepto agua) antes de la realización de ciertos exámenes de laboratorio. |
| **Unidades de Medida Clínicas** | Forma estandarizada en que se reportan los resultados de los exámenes cuantitativos (ej: mg/dL, mmol/L, UI/L, %, g/L). |
| **Laboratorio Clínico** | Establecimiento donde se realizan análisis de muestras biológicas para contribuir al diagnóstico, prevención y tratamiento de enfermedades. |
| **Bacteriólogo** | Profesional de la salud capacitado para realizar e interpretar análisis clínicos de muestras biológicas, responsable de la validación de resultados. |
| **Auxiliar de Enmería** | Personal técnico capacitado para la toma de muestras biológicas de los pacientes, siguiendo protocolos establecidos. |
| **Resultado Clínico** | Información generada a partir del análisis de una muestra biológica, que puede incluir valores numéricos, observaciones o interpretaciones según el tipo de examen. |
| **Orden Médica** | Solicitud formal emitida por un profesional de la salud para la realización de uno o más exámenes clínicos a un paciente específico. |

---

# Sección 2. Determinación de necesidades

## Requisitos funcionales

Identificación y Elicitación de Requisitos Funcionales

Para la identificación de los requisitos funcionales del sistema se aplicaron técnicas de Elicitación de Requerimientos, con el fin de comprender el contexto operativo de un laboratorio clínico y definir las funcionalidades necesarias para mejorar la entrega y consulta de resultados clínicos mediante una plataforma digital.

El proceso se llevó a cabo principalmente a través de trabajo colaborativo entre nosotros, basándose en el conocimiento previo del dominio del problema.

Técnicas de Elicitación Utilizadas
1. Lluvia de ideas

Se realizaron sesiones de lluvia de ideas entre los dos integrantes del equipo de desarrollo, tanto de forma presencial como virtual.
Durante estas sesiones se discutieron:

Los procesos actuales del laboratorio clínico.

Las limitaciones del modelo tradicional de entrega de resultados.

Las oportunidades de digitalización, especialmente en la consulta y experiencia remota de la entrega resultados por parte de los pacientes.

Estas sesiones permitieron identificar las funcionalidades principales del sistema y estructurarlas posteriormente en épicas e historias de usuario.

2. Análisis del dominio del problema (experiencia previa)

Uno de los integrantes del equipo cuenta con experiencia previa en el entorno de un laboratorio clínico, lo que permitió describir y explicar al otro integrante:

El flujo actual de atención a pacientes.

El proceso de registro y manejo de órdenes médicas.

La forma en que se generan, almacenan y entregan los resultados clínicos.

Las dificultades actuales en la entrega física o manual de resultados.

Este conocimiento fue clave para identificar la oportunidad de ofrecer una solución de digitalización, enfocada en mejorar la accesibilidad, seguridad, eficiencia y experiencia en la entrega de resultados a los pacientes.

3. Reuniones de validación internas

Se realizaron reuniones internas entre los dos integrantes del equipo para validar las ideas propuestas, depurar requisitos y definir el alcance del sistema.
Estas reuniones permitieron priorizar las funcionalidades más relevantes para una primera versión del producto, enfocándose en el valor que aporta la digitalización del proceso de entrega de resultados.

Personas que Participaron

En el proceso de elicitación de requisitos participaron únicamente:

Los dos integrantes del equipo de desarrollo del proyecto.

Uno de los integrantes aportó conocimiento del contexto real de funcionamiento de un laboratorio clínico, mientras que el otro contribuyó desde el análisis técnico y estructuración del sistema.

Fechas de Realización

El proceso de elicitación de requisitos se llevó a cabo durante la semana posterior a haber elegido este proyecto.

Evidencias del Proceso

Como evidencia del proceso de elicitación de requisitos se cuenta con:

Backlog del producto con épicas e historias de usuario.

Diagramas y representaciones visuales como el User Story Mapping, donde se organiza el flujo funcional del sistema.

Reuniones con el Product Owner y con el equipo de desarrollo

# Definición de los Requisitos Funcionales
RF-01. Navegación y contacto global
El sistema debe permitir la navegación fluida entre todas sus vistas y mostrar de forma persistente opciones de contacto, incluyendo un botón de WhatsApp con mensaje predefinido y un mapa de Google Maps con la ubicación del laboratorio en el footer.

RF-02. Gestión y exploración de servicios clínicos
El sistema debe mostrar el catálogo completo de servicios clínicos ofrecidos y permitir su exploración mediante filtros por tipo de muestra y rama clínica, facilitando la búsqueda de exámenes por parte del paciente.

RF-03. Guía y redirección para agendamiento
El sistema debe guiar al usuario mediante un flujo paso a paso para el agendamiento de citas y permitir la redirección a un sistema externo (Calendly) para completar el proceso de reserva.

RF-04. Autenticación y roles de usuario
El sistema debe permitir el acceso mediante usuario y contraseña para pacientes y personal del laboratorio, diferenciando permisos y funcionalidades según el rol autenticado.

RF-05. Registro y administración de pacientes
El sistema debe permitir al personal del laboratorio registrar pacientes con información clínica básica, gestionar órdenes médicas asociadas y asignar uno o varios exámenes a cada orden.

RF-06. Historial clínico del paciente
El sistema debe almacenar y mantener el historial clínico de exámenes del paciente, garantizando su consulta organizada y cronológica.

RF-07. Ingreso y publicación de resultados
El sistema debe permitir al personal del laboratorio ingresar resultados de exámenes clínicos y publicarlos de forma segura para su consulta por parte del paciente.

RF-08. Consulta, descarga y generación de resultados
El sistema debe permitir al paciente consultar resultados específicos, descargarlos y generar un archivo PDF con sus resultados clínicos.

RF-09. Notificación de disponibilidad de resultados
El sistema debe notificar automáticamente al paciente cuando sus resultados clínicos estén disponibles para consulta.

RF-10. Chat omnipresente y asistido
El sistema debe ofrecer un widget de chat accesible desde cualquier página, capaz de mantener el contexto de la conversación durante la sesión.

RF-11. Comprensión de lenguaje natural y documentos
El sistema debe permitir al paciente escribir solicitudes de exámenes en lenguaje natural, adjuntar órdenes médicas en formato PDF y reconocer exámenes incluso con variaciones ortográficas o sinónimos.

RF-12. Manejo de ambigüedad y atención humana
Cuando el sistema no identifique un examen solicitado, debe sugerir exámenes similares o facilitar la opción de contacto con un humano vía WhatsApp.

RF-13. Explicación de resultados en lenguaje no técnico
El sistema debe explicar los parámetros de los resultados clínicos en un lenguaje comprensible para pacientes no especializados.

RF-14. Recomendaciones de bienestar personalizadas
El sistema debe generar recomendaciones generales de bienestar basadas en los resultados, personalizadas según valores fuera de rango, sin incluir diagnósticos ni tratamientos médicos.

---

## Análisis de la competencia

En esta sección se identifican **mínimo tres (3) aplicaciones** que ofrezcan funcionalidades similares a las que se planean implementar en el proyecto.

Por cada aplicación se debe especificar:

- Empresa que la ofrece  
- Costo (si aplica)  
- Breve descripción  
- Factor diferenciador frente a la solución propuesta

| Aplicación | Empresa | Costo | Diferenciador |
|-----------|---------|-------|---------------|
|           |         |       |               |
|           |         |       |               |
|           |         |       |               |

---

# Sección 3. User Story Mapping y Backlog del Producto

## Story Mapping

<img width="1520" height="855" alt="image" src="https://github.com/user-attachments/assets/4a478b44-2e5d-4975-8bba-4a75379114e5" />

Link del User Story mapping https://miro.com/app/board/uXjVGEfmHyg=/

---

## Backlog del producto

El Backlog del producto debe diligenciarse en la plataforma de gestión de proyectos definida por el equipo (por ejemplo, Jira, Trello, GitHub Projects).

Se debe agregar el **enlace al Backlog** dentro de la Wiki o README del repositorio.

**Condiciones mínimas:**
- Mínimo **20 historias de usuario**
- Al menos **3 épicas**

---

## Sprint 1 – Planning

En esta sección se detallan las historias de usuario asignadas al **Sprint 1**.

Cada historia de usuario debe incluir obligatoriamente:

- Lista de tareas a realizar  
- Criterios de aceptación  
- Estimación de esfuerzo  
- Responsable  

Esta información debe reflejar la planificación real del Sprint y estar alineada con el Backlog del producto.

# Diseño de la Arquitectura

### Alcance

Este apartado describe el alcance del **MVP (Producto Mínimo Viable)** que se desarrollará para la aplicación web del laboratorio clínico, en relación con la solución completa planteada.

El MVP se enfocará en cubrir las funcionalidades esenciales para la operación básica del laboratorio y la interacción con los pacientes, incluyendo:
- Consulta de servicios clínicos.
- Agendamiento de citas mediante redirección a un sistema externo.
- Registro y gestión básica de pacientes.
- Ingreso y publicación de resultados clínicos.
- Consulta y descarga de resultados por parte del paciente.
- Comunicación básica mediante un chat asistido.

Funcionalidades avanzadas o complementarias podrán ser consideradas en futuras iteraciones del proyecto.

---

### Dimensiones del Sistema y Requisitos No Funcionales

El sistema está diseñado para operar en un entorno de laboratorio clínico de tamaño pequeño a mediano.

**Dimensiones del sistema:**
- Usuarios concurrentes estimados: entre 50 y 150 usuarios.
- Peticiones esperadas por segundo: entre 10 y 30 solicitudes.
- Tiempo de respuesta esperado:
  - Navegación general: menor a 3 segundos.
  - Consulta de resultados: menor a 2 segundos.
  - Descarga de resultados en PDF: menor a 5 segundos.

**Requisitos no funcionales:**
- **Seguridad:** Autenticación por usuario y contraseña, control de acceso por roles y protección de datos clínicos.
- **Privacidad:** Acceso restringido a los resultados clínicos, cumpliendo normativas de protección de datos.
- **Usabilidad:** Interfaz clara, intuitiva y accesible para usuarios no técnicos.
- **Disponibilidad:** Acceso al sistema desde navegadores web modernos.
- **Accesibilidad:** Diseño responsivo y compatible con dispositivos móviles.

---

### Modelado del Dominio

El dominio del sistema está compuesto por las siguientes entidades principales:

- **Paciente:** Persona que accede a la aplicación para consultar resultados y agendar citas.
- **Personal del laboratorio:** Incluye auxiliares de enfermería y bacteriólogos, encargados del registro de muestras y resultados.
- **Examen clínico:** Representa los diferentes análisis que ofrece el laboratorio.
- **Orden médica:** Agrupa uno o varios exámenes asociados a un paciente.
- **Resultado clínico:** Información generada a partir del análisis de una muestra.
- **Cita:** Registro de la fecha y hora para la toma de muestras.

Estas entidades se relacionan entre sí para permitir la trazabilidad completa del proceso clínico, desde la toma de la muestra hasta la entrega de resultados.

Se utilizarán diagramas como:
- Diagrama entidad-relación (ER).
- Diagrama de clases.
- Diagrama de contexto acotado.

---

### Descripción de los Componentes

La arquitectura del sistema se compone de los siguientes componentes principales:

- **Frontend Web:** Interfaz gráfica utilizada por pacientes y personal del laboratorio.
  - Tecnología: Aplicación web responsiva.
- **Backend / API:** Encargado de la lógica de negocio, validaciones y control de acceso.
  - Tecnología: API REST.
- **Módulo de Autenticación:** Gestiona el inicio de sesión y los roles de usuario.
- **Módulo de Gestión Clínica:** Maneja pacientes, órdenes médicas, exámenes y resultados.
- **Base de Datos:** Almacena información clínica y administrativa.
- **Módulo de Notificaciones:** Envía avisos al paciente cuando los resultados están disponibles.
- **Chat Asistido:** Permite la comunicación entre el paciente y el sistema o personal humano.

Cada componente interactúa mediante interfaces bien definidas para garantizar modularidad y escalabilidad.

---

### Diagrama de Componentes del Sistema

El diagrama de componentes representa la solución arquitectónica propuesta, mostrando la interacción entre el frontend, el backend, los módulos internos y la base de datos.

Este diseño se justifica por:
- Separación clara de responsabilidades.
- Facilidad de mantenimiento y escalabilidad.
- Adecuación a una aplicación web con manejo de información sensible.
- Cumplimiento de los requisitos no funcionales prioritarios, especialmente seguridad y disponibilidad.

---

# Diseño de Interfaces

### Prototipo

Se presentará un **prototipo dinámico (mockup interactivo)** de la aplicación web, el cual permitirá visualizar la navegación entre pantallas, los flujos principales del sistema y la interacción del usuario con las funcionalidades clave.

Este prototipo servirá como base para las primeras pruebas de aceptación y validación con los usuarios finales.

---

### Prueba de Prototipo

Se realizará una sesión de pruebas iniciales utilizando el prototipo, en la cual se evaluarán casos de uso básicos como:
- Navegación entre secciones.
- Consulta de servicios.
- Acceso a resultados clínicos.
- Agendamiento de citas.

Durante esta sesión se documentará la retroalimentación del usuario y se registrará si el diseño propuesto es aceptado para continuar con la fase de desarrollo.

