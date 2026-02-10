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

| Nombre del integrante | Correo institucional | Rol en el proyecto |
|----------------------|---------------------|-------------------|
|Jesús David Gómez Ávila|jdgomeza3@eafit.edu.co|Frontend developer/Tester|
|Bayron David Mena Rodriguez|bdmenar@eafit.edu.co  |Backend/Scrum

---

## Público objetivo y contexto

La Aplicación Web del Laboratorio Clínico es el sistema central que recibe, procesa y distribuye la información relacionada con pacientes, muestras y resultados de exámenes.

<img width="1264" height="648" alt="image" src="https://github.com/user-attachments/assets/96ae23ba-a997-4b10-a896-014076f3b573" />

Link diagrama: https://miro.com/app/board/uXjVGElbzGU=/

El auxiliar de enfermería interactúa con la aplicación registrando la toma de muestras. Esta información es enviada al sistema para dejar constancia de que la muestra fue recolectada correctamente, permitiendo su posterior procesamiento y seguimiento dentro del laboratorio.

El bacteriólogo se comunica con la aplicación ingresando los resultados de los exámenes clínicos. Estos resultados son cargados al sistema una vez finalizados los análisis de laboratorio, quedando almacenados y disponibles para su consulta.

El paciente interactúa con la aplicación web para consultar sus resultados clínicos y realizar el agendamiento de citas. Una vez los resultados han sido ingresados y validados por el bacteriólogo, la aplicación genera y envía el informe de resultados al paciente, permitiéndole acceder a su información de manera segura.

---

## Descripción del proceso de interacción

<img width="839" height="733" alt="image" src="https://github.com/user-attachments/assets/6a9a4820-479f-4367-b6f1-4adaafd9d74a" />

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
| ID     | Nombre del Requisito                              | Descripción |
|--------|--------------------------------------------------|-------------|
| RF-01  | Navegación y contacto global                     | El sistema debe permitir la navegación fluida entre todas sus vistas y mostrar de forma persistente opciones de contacto, incluyendo un botón de WhatsApp con mensaje predefinido y un mapa de Google Maps con la ubicación del laboratorio en el footer. |
| RF-02  | Gestión y exploración de servicios clínicos      | El sistema debe mostrar el catálogo completo de servicios clínicos ofrecidos y permitir su exploración mediante filtros por tipo de muestra y rama clínica, facilitando la búsqueda de exámenes por parte del paciente. |
| RF-03  | Guía y redirección para agendamiento             | El sistema debe guiar al usuario mediante un flujo paso a paso para el agendamiento de citas y permitir la redirección a un sistema externo (Calendly) para completar el proceso de reserva. |
| RF-04  | Autenticación y roles de usuario                 | El sistema debe permitir el acceso mediante usuario y contraseña para pacientes y personal del laboratorio, diferenciando permisos y funcionalidades según el rol autenticado. |
| RF-05  | Registro y administración de pacientes           | El sistema debe permitir al personal del laboratorio registrar pacientes con información clínica básica, gestionar órdenes médicas asociadas y asignar uno o varios exámenes a cada orden. |
| RF-06  | Historial clínico del paciente                   | El sistema debe almacenar y mantener el historial clínico de exámenes del paciente, garantizando su consulta organizada y cronológica. |
| RF-07  | Ingreso y publicación de resultados              | El sistema debe permitir al personal del laboratorio ingresar resultados de exámenes clínicos y publicarlos de forma segura para su consulta por parte del paciente. |
| RF-08  | Consulta, descarga y generación de resultados    | El sistema debe permitir al paciente consultar resultados específicos, descargarlos y generar un archivo PDF con sus resultados clínicos. |
| RF-09  | Notificación de disponibilidad de resultados     | El sistema debe notificar automáticamente al paciente cuando sus resultados clínicos estén disponibles para consulta. |
| RF-10  | Chat omnipresente y asistido                     | El sistema debe ofrecer un widget de chat accesible desde cualquier página, capaz de mantener el contexto de la conversación durante la sesión. |
| RF-11  | Comprensión de lenguaje natural y documentos     | El sistema debe permitir al paciente escribir solicitudes de exámenes en lenguaje natural, adjuntar órdenes médicas en formato PDF y reconocer exámenes incluso con variaciones ortográficas o sinónimos. |
| RF-12  | Manejo de ambigüedad y atención humana           | Cuando el sistema no identifique un examen solicitado, el sistema debe sugerir exámenes similares o facilitar la opción de contacto con un humano vía WhatsApp. |
|RF-13|Administración básica de inventario|El sistema debe permitir registrar y administrar el inventario de reactivos e insumos del laboratorio, incluyendo cantidades disponibles y unidades de medida.|
|RF 14|Registro de movimientos de inventario|El sistema debe permitir registrar entradas y salidas de inventario asociadas a reposiciones y consumos diarios o por jornada.|
|RF 15|Acceso de empresas remitentes|El sistema debe permitir a empresas remitentes acceder mediante credenciales propias para consultar el estado y descargar resultados de las órdenes médicas que hayan enviado al laboratorio.|


---

## Análisis de la competencia

| Aplicación   | Diferenciador |
|-------------|---------------|
| **BIOFERENCIA** | Plataforma enfocada exclusivamente en usuarios registrados. Su principal limitación es que no ofrece información ni orientación previa a pacientes que aún no están vinculados al sistema, lo que reduce la accesibilidad inicial. |
| **SYNLAB** | Sitio web robusto y bien estructurado, con amplia información sobre servicios clínicos. Sin embargo, no incorpora herramientas de inteligencia artificial ni mecanismos de asesoría personalizada que ayuden al paciente a comprender mejor sus exámenes o resultados. |
| **CENTROLAB** | Plataforma integrada a un hospital, donde se mezclan servicios clínicos generales con los del laboratorio. Esta integración genera una sobrecarga de información y dificulta que el usuario se enfoque exclusivamente en los servicios de laboratorio clínico. |

El análisis de las aplicaciones existentes evidencia que, aunque estas plataformas ofrecen servicios funcionales y consolidados, presentan limitaciones en términos de accesibilidad, enfoque y acompañamiento al paciente. En cambio, la aplicación web propuesta busca diferenciarse al ofrecer una experiencia más clara y centrada en el paciente, integrando orientación inteligente, comunicación accesible y una estructura enfocada exclusivamente en los procesos del laboratorio clínico.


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
- Registro y gestión básica de pacientes
- Gestión de inventario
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
**Paciente**
El paciente es la persona que se realiza los exámenes clínicos en el laboratorio.

Responsabilidades:

Consultar y descargar resultados
Asociar a órdenes médicas
Mantener historial clínico

**Personal del Laboratorio**
Usuario interno del sistema que realiza operación clínica.

Tipos:
Auxiliar de enfermería
Bacteriólogo

Responsabilidades:
Registrar toma de muestras
Ingresar y validar resultados
Gestionar pacientes y órdenes

**Empresa Remitente**
Entidades externas (otro laboratorio o institución médica) que envían órdenes médicas hacia el laboratorio.

Responsabilidades:

Consultar estado de órdenes remitidas
Descargar resultados de los asociados

**Orden Médica**
Documento que une uno o varios exámenes solicitados para un paciente.

Responsabilidades:
Asociar paciente con exámenes
Servir como base para resultados clínicos

**Examen Clínico**
Representa un tipo de prueba ofrecida por el laboratorio.

Responsabilidades:

Definir tipo de muestra
Definir tipo de resultado (cualitativo / cuantitativo)

**Resultado Clínico**
Información generada tras el análisis de una muestra.

Responsabilidades:

Almacenar resultados por examen
Asociarse a una orden médica

**Cita**
Representa el agendamiento para la toma de muestras.

Responsabilidades:

Registrar fecha y hora de atención
Asociarse a un paciente

**Inventario**
Representa los reactivos e insumos del laboratorio.

Responsabilidades:
Controlar disponibilidad
Generar alertas por mínimos

**Movimiento de Inventario**
Registro histórico de entradas y salidas de inventario.

Responsabilidades:
Registrar reposiciones y consumos

![Bioanalisis drawio](https://github.com/user-attachments/assets/4b74c471-e1d1-4bcc-aaea-9adef32cface)
---

# Componentes y Subsistemas de la Arquitectura del Proyecto

El sistema propuesto se fundamenta en una **arquitectura Cliente–Servidor**, con una separación clara de responsabilidades entre la **capa de presentación (frontend)**, la **lógica de negocio (backend)** y la **capa de persistencia de datos**. Este enfoque arquitectónico permite mejorar la mantenibilidad, escalabilidad y seguridad del sistema.

A continuación, se describen los principales componentes y subsistemas que conforman la arquitectura, junto con las tecnologías utilizadas para su implementación.

## Componente de Presentación (Frontend Web)

Este componente es responsable de la **interacción directa con los usuarios del sistema**, proporcionando las interfaces necesarias para que pacientes, personal del laboratorio y empresas remitentes puedan acceder a las funcionalidades de manera intuitiva, eficiente y segura.

Además, gestiona la navegación entre vistas y la comunicación con el backend mediante servicios web.

## Componente de Lógica de Negocio (Backend / API)

Este componente centraliza la **lógica de negocio del sistema**, encargándose de validar las reglas del dominio clínico, gestionar los procesos operativos del laboratorio y controlar el acceso a la información.

El backend expone una **API RESTful**, la cual es consumida por el frontend para el intercambio de datos de forma estructurada y segura.

## Componente de Persistencia de Datos (Base de Datos)

Este componente se encarga del **almacenamiento persistente de la información del sistema**, garantizando la integridad, consistencia y disponibilidad de los datos clínicos y administrativos.

La persistencia se gestiona mediante un sistema de base de datos relacional que soporta transacciones y relaciones complejas, fundamentales para el contexto de un laboratorio clínico.

## Componente de Autenticación y Autorización

Este componente controla el **acceso seguro al sistema**, verificando la identidad de los usuarios y restringiendo el acceso a las funcionalidades según su rol (paciente, personal del laboratorio o empresa remitente).

Permite asegurar que cada usuario solo pueda acceder a la información y operaciones que le correspondan.

## Componente de Integración con Servicios Externos

Este componente permite la **interacción con servicios externos** que complementan la funcionalidad principal del laboratorio, sin que la lógica crítica del sistema dependa directamente de ellos.

Entre estos servicios se incluyen plataformas de agendamiento, servicios de localización y herramientas de procesamiento inteligente.

## Componente de Seguridad y Comunicaciones

Este componente garantiza la **comunicación segura** entre los distintos componentes del sistema, protegiendo la información sensible mediante mecanismos de autenticación, autorización y control de acceso.

Su objetivo principal es salvaguardar la confidencialidad y la integridad de los datos durante su transmisión y procesamiento.

## Tecnologías Propuestas

- **Frontend:**  
  *Next.js con TypeScript*, seleccionado por su soporte a componentes reutilizables, renderizado del lado del servidor (SEO) y alto rendimiento en aplicaciones web modernas.

- **Backend:**  
  *Django REST Framework*, elegido por su estructura robusta, claridad arquitectónica y facilidad para desarrollar APIs RESTful seguras y escalables.

- **Persistencia de Datos:**  
  *PostgreSQL*, base de datos relacional adecuada para sistemas altamente transaccionales y con requerimientos de integridad de datos.

- **Integraciones Externas:**  
  *Calendly*, *OpenAI u OLLAMA*, *Google Maps* y *API de VELEZLAB*.

- **Control de Versiones:**  
  *Git*.

- **Repositorio de Código:**  
  *GitHub*.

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

https://github.com/user-attachments/assets/d04bf152-7147-42d5-b70a-87fc19c28815

Link mockup: https://www.figma.com/make/vVRfRKxZmI38UhP0D0N1Xa/Sin-t%C3%ADtulo?fullscreen=1&t=5SWpPrwBX86t6rja-1

---

### Prueba de Prototipo
https://github.com/user-attachments/assets/c9e7ee7b-44c3-459c-a278-6ed8f1e2f847


