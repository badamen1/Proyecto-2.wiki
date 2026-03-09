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
## Evidencia reuniones con el Product Owner
<img width="1600" height="850" alt="image" src="https://github.com/user-attachments/assets/5dc0e331-848a-41af-8d5e-a65b0bad687e" />
<img width="1600" height="829" alt="image" src="https://github.com/user-attachments/assets/2a1ede63-a9fd-40a6-bcfd-0b9f3284e1a6" />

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

| Aplicación      | Diferenciador |
|----------------|---------------|
| **BIOFERENCIA** | Plataforma enfocada exclusivamente en usuarios registrados. Su principal limitación es que no ofrece información ni orientación previa a pacientes que aún no están vinculados al sistema, lo que reduce la accesibilidad inicial y la experiencia de nuevos usuarios. |
| **SYNLAB**      | Sitio web robusto y bien estructurado, con amplia información sobre servicios clínicos. Sin embargo, no incorpora herramientas de inteligencia artificial ni mecanismos de asesoría personalizada que faciliten la comprensión de exámenes y resultados clínicos por parte del paciente. |
| **CENTROLAB**   | Plataforma integrada a un hospital, donde se combinan servicios hospitalarios generales con los del laboratorio clínico. Esta integración genera una sobrecarga de información y dificulta que el usuario se enfoque exclusivamente en los servicios del laboratorio. |

Enlaces a plataformas:
- https://resultadosbioreferencia.atheneasoluciones.com/Account/RecuperarContrasena?returnurl=consultapaciente
- https://www.centrolab.com.co/resultados
- https://www.synlab.co/portal-de-resultados/laboratorio-clinico/



El análisis de las aplicaciones existentes evidencia que, aunque estas plataformas ofrecen servicios funcionales y consolidados, presentan limitaciones en términos de accesibilidad, enfoque y acompañamiento al paciente. En cambio, la aplicación web propuesta busca diferenciarse al ofrecer una experiencia más clara y centrada en el paciente, integrando orientación inteligente, comunicación accesible y una estructura enfocada exclusivamente en los procesos del laboratorio clínico.


---

# Sección 3. User Story Mapping y Backlog del Producto

## Story Mapping
![Copia de User Story Mapping (2)](https://github.com/user-attachments/assets/3a43f420-5386-4024-ad3b-749064f008e4)


Link del User Story mapping https://miro.com/app/board/uXjVGCuYLyI=/?share_link_id=852794088447

---

## Backlog del producto

Backlog: https://github.com/users/badamen1/projects/3/views/1

---

## Sprint 1 – Planning
# Historias de Usuario – Sistema de Laboratorio Clínico

| ID | Título | Historia de Usuario | Tareas | Criterios de Aceptación | Estimación |
|----|--------|--------------------|--------|------------------------|------------|
| HU-01 | Navegación general del sistema | Como visitante, quiero navegar entre todas las vistas del sistema, para acceder fácilmente a la información del laboratorio. | - Diseñar estructura básica de navegación (menú principal).<br>- Crear vistas principales (inicio, servicios, contacto).<br>- Implementar enlaces entre vistas.<br>- Validar navegación desde diferentes páginas. | - El usuario puede moverse entre todas las vistas sin errores.<br>- El menú está disponible en todas las páginas.<br>- No existen enlaces rotos. | 5 puntos de historia |
| HU-02 | Botón de contacto por WhatsApp | Como visitante, quiero ver un botón de WhatsApp visible desde cualquier página, para contactar rápidamente al laboratorio. | - Definir número oficial del laboratorio.<br>- Agregar botón flotante visible en todas las vistas.<br>- Configurar redirección automática a WhatsApp.<br>- Probar funcionamiento en desktop y móvil. | - El botón es visible desde cualquier página.<br>- Al hacer clic, abre WhatsApp con el número correcto.<br>- Funciona sin afectar la navegación. | 3 puntos de historia |
| HU-03 | Visualización de ubicación del laboratorio | Como visitante, quiero visualizar la ubicación del laboratorio en un mapa, para saber cómo llegar. | - Definir dirección oficial del laboratorio.<br>- Integrar mapa embebido.<br>- Mostrar la ubicación en la vista de contacto.<br>- Validar que el mapa cargue correctamente. | - El mapa se muestra correctamente.<br>- La ubicación corresponde a la dirección real.<br>- Es accesible desde la navegación principal. | 3 puntos de historia |
| HU-04 | Catálogo de servicios clínicos | Como paciente, quiero ver el catálogo completo de servicios clínicos, para conocer los exámenes disponibles. | - Diseñar vista de catálogo.<br>- Conectar la vista a la base de datos local.<br>- Mostrar nombre, descripción básica y tipo de examen.<br>- Validar carga correcta de datos. | - El catálogo muestra todos los exámenes registrados.<br>- La información es clara y legible.<br>- No se muestran datos vacíos o inconsistentes. | 5 puntos de historia |
| HU-05 | Inicio de sesión de pacientes | Como paciente, quiero ingresar al sistema con usuario y contraseña, para acceder de forma segura a mi información clínica. | - Crear formulario de inicio de sesión.<br>- Validar credenciales contra la base de datos local.<br>- Manejar errores de autenticación.<br>- Redirigir al panel del paciente. | - El paciente puede iniciar sesión con credenciales válidas.<br>- El sistema rechaza accesos incorrectos.<br>- La sesión se mantiene activa mientras navega. | 8 puntos de historia |
| HU-06 | Control de acceso por roles | Como sistema, quiero diferenciar los permisos según el rol del usuario, para proteger la información sensible. | - Definir roles básicos (paciente, personal).<br>- Configurar reglas de acceso por rol.<br>- Restringir vistas sensibles.<br>- Probar accesos no autorizados. | - Un paciente solo accede a su información.<br>- El personal accede a funciones administrativas.<br>- El sistema bloquea accesos indebidos. | 8 puntos de historia |
| HU-14 | Agendamiento de toma de muestra a domicilio | Como paciente, quiero agendar la toma de muestra a domicilio, indicando mi dirección y datos de contacto, para realizarme los exámenes sin desplazarme al laboratorio. | - Diseñar formulario de solicitud de toma de muestra a domicilio.<br>- Capturar dirección, referencias y datos de contacto.<br>- Validar disponibilidad del servicio según zona.<br>- Integrar el agendamiento con Calendly.<br>- Registrar la solicitud de toma de muestra en el sistema.<br>- Notificar al personal del laboratorio sobre la solicitud. | - El paciente puede solicitar toma de muestra a domicilio desde el sistema.<br>- La dirección y datos de contacto quedan registrados correctamente.<br>- El sistema confirma que la solicitud fue enviada.<br>- El personal del laboratorio puede consultar las solicitudes registradas.<br>- La solicitud no modifica información clínica proveniente de FASIL. | 8 puntos de historia |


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
## Entidades y Responsabilidades del Sistema

| Entidad | Descripción | Responsabilidades |
|--------|-------------|-------------------|
| **Paciente** | Persona que se realiza los exámenes clínicos en el laboratorio. | Consultar y descargar resultados.<br>Asociarse a órdenes médicas.<br>Mantener historial clínico. |
| **Personal del Laboratorio** | Usuario interno del sistema que realiza la operación clínica. | Registrar toma de muestras.<br>Ingresar y validar resultados.<br>Gestionar pacientes y órdenes médicas. |
| **Empresa Remitente** | Entidades externas (otro laboratorio o institución médica) que envían órdenes médicas al laboratorio. | Consultar el estado de las órdenes remitidas.<br>Descargar resultados asociados. |
| **Orden Médica** | Documento que une uno o varios exámenes solicitados para un paciente. | Asociar paciente con exámenes.<br>Servir como base para los resultados clínicos. |
| **Examen Clínico** | Representa un tipo de prueba diagnóstica ofrecida por el laboratorio. | Definir tipo de muestra.<br>Definir tipo de resultado (cualitativo / cuantitativo). |
| **Resultado Clínico** | Información generada tras el análisis de una muestra clínica. | Almacenar resultados por examen.<br>Asociarse a una orden médica. |
| **Cita** | Representa el agendamiento para la toma de muestras. | Registrar fecha y hora de atención.<br>Asociarse a un paciente. |
| **Inventario** | Representa los reactivos e insumos del laboratorio. | Controlar disponibilidad.<br>Generar alertas por niveles mínimos. |
| **Movimiento de Inventario** | Registro histórico de entradas y salidas del inventario. | Registrar reposiciones y consumos de insumos. |


![Bioanalisis drawio](https://github.com/user-attachments/assets/4b74c471-e1d1-4bcc-aaea-9adef32cface)

Link: https://drive.google.com/file/d/11sVvQ7JCJzqgtgwyDGqBwwaPkS9om6Y2/view?usp=sharing

---

# Componentes y Subsistemas de la Arquitectura del Proyecto

El sistema propuesto se fundamenta en una **arquitectura Cliente–Servidor**, con una separación clara de responsabilidades entre la **capa de presentación (frontend)**, la **lógica de negocio (backend)** y la **capa de persistencia de datos**. Este enfoque arquitectónico permite mejorar la mantenibilidad, escalabilidad y seguridad del sistema.

A continuación, se describen los principales componentes y subsistemas que conforman la arquitectura, junto con las tecnologías utilizadas para su implementación.

| Componente | Descripción |
|----------|-------------|
| **Componente de Presentación (Frontend Web)** | Responsable de la interacción directa con los usuarios del sistema. Proporciona interfaces intuitivas, eficientes y seguras para pacientes, personal del laboratorio y empresas remitentes. Gestiona la navegación entre vistas y la comunicación con el backend mediante servicios web. |
| **Componente de Lógica de Negocio (Backend / API)** | Centraliza la lógica de negocio del sistema. Valida las reglas del dominio clínico, gestiona los procesos operativos del laboratorio y controla el acceso a la información. Expone una API RESTful consumida por el frontend para el intercambio estructurado y seguro de datos. |
| **Componente de Persistencia de Datos (Base de Datos)** | Encargado del almacenamiento persistente de la información clínica y administrativa. Garantiza integridad, consistencia y disponibilidad de los datos mediante una base de datos relacional que soporta transacciones y relaciones complejas. |
| **Componente de Autenticación y Autorización** | Controla el acceso seguro al sistema verificando la identidad de los usuarios y restringiendo funcionalidades según su rol (paciente, personal del laboratorio o empresa remitente). Asegura que cada usuario solo acceda a la información que le corresponde. |
| **Componente de Integración con Servicios Externos** | Permite la interacción con servicios externos que complementan el sistema sin afectar la lógica crítica. Incluye plataformas de agendamiento, servicios de localización y herramientas de procesamiento inteligente. |
| **Componente de Seguridad y Comunicaciones** | Garantiza la comunicación segura entre los componentes del sistema. Protege la información sensible mediante autenticación, autorización y control de acceso, asegurando la confidencialidad e integridad de los datos durante su transmisión y procesamiento. |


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
![Diagrama de Componentes Bioanalisis drawio](https://github.com/user-attachments/assets/e4616078-52e6-4748-a548-dbb1f89cdcf1)

Link: https://drive.google.com/file/d/1UQ2GbD50c0H5mpj5ysrNf-I3ovsBoif5/view?usp=sharing

---

# Diseño de Interfaces

### Prototipo

https://github.com/user-attachments/assets/d04bf152-7147-42d5-b70a-87fc19c28815

Link mockup: https://www.figma.com/make/vVRfRKxZmI38UhP0D0N1Xa/Sin-t%C3%ADtulo?fullscreen=1&t=5SWpPrwBX86t6rja-1

---

### Prueba de Prototipo
https://github.com/user-attachments/assets/c9e7ee7b-44c3-459c-a278-6ed8f1e2f847


