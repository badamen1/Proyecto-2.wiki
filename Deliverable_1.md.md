# Sección 1. Generalidades del Proyecto

## Descripción del problema y su solución software

El Laboratorio Clínico Bioanálisis presenta una alta cantidad de consultas relacionadas con la preparación previa a los exámenes clínicos y con la interpretación de los resultados entregados a los pacientes. Esta situación genera reprocesos, repetición de pruebas por preparación incorrecta, aumento en la carga operativa del personal y una experiencia limitada para los pacientes fuera del horario de atención.

Como solución, se propone el desarrollo de dos asistentes virtuales basados en Inteligencia Artificial integrados al sitio web del laboratorio. El primero permitirá a los pacientes conocer de forma inmediata y personalizada cómo prepararse para sus exámenes clínicos, sin necesidad de autenticación. El segundo asistente estará orientado a la explicación de resultados y recomendaciones generales de bienestar para pacientes autenticados. Estas soluciones buscan mejorar la experiencia del paciente, reducir errores de preparación, optimizar el uso de recursos internos y diferenciar al laboratorio frente a la competencia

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

Para la identificación de los requisitos funcionales se deben utilizar **técnicas de Elicitación de Requerimientos**, tales como:

- Entrevistas  
- Encuestas  
- Lluvia de ideas  
- Observación  
- Análisis de documentos  

Es obligatorio documentar todo el proceso, indicando:

- Técnicas utilizadas  
- Personas que participaron  
- Fecha de realización  
- Evidencias del proceso (capturas, actas, formularios, etc.)

Los requisitos funcionales deben describir claramente qué acciones debe permitir el sistema y cómo debe comportarse ante determinadas situaciones.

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

Se realiza el **User Story Mapping** del sistema, identificando actividades, tareas y flujos principales del usuario.

El Story Mapping puede elaborarse en herramientas externas como **Canva** o **Miro**, y se debe incluir el enlace correspondiente en esta sección.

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

