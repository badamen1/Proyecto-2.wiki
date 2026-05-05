# Entregables – Sprint 2

---
# Sección 1. Finanzas

En esta sección se presenta una estimación de los costos necesarios para el desarrollo y operación de la solución propuesta. Se consideran tanto los costos iniciales para la puesta en marcha del sistema como los costos asociados a su funcionamiento continuo.

---

## 1.1 Presupuesto Pre-Operación

El siguiente presupuesto corresponde a los costos necesarios para el desarrollo inicial del sistema antes de su lanzamiento al mercado. Incluye recursos humanos, tecnológicos y de promoción.

| Rubro                         | Unidad        | Costo Unitario (COP) | Cantidad | Subtotal (COP) |
|------------------------------|--------------|----------------------|----------|----------------|
| Personal (Desarrolladores)   | Mes          | 2,000,000            | 2        | 4,000,000      |
| Equipos (Computadores)       | Unidad       | 3,000,000            | 2        | 6,000,000      |
| Licencias (API IA)           | Suscripción  | 200,000              | 2        | 400,000        |
| Activos Digitales (Dominio + Hosting) | Año | 300,000 | 1 | 300,000 |
| Transporte                   | Mes          | 100,000              | 2        | 200,000        |
| Publicidad inicial           | Campaña      | 500,000              | 1        | 500,000        |
| **TOTAL**                    |              |                      |          | **11,400,000** |

---

## 1.2 Presupuesto de la Operación

Una vez el sistema entra en funcionamiento, es necesario considerar los costos asociados a su mantenimiento y uso. Estos se dividen en costos fijos y variables.

### Costos Fijos

Los costos fijos corresponden a aquellos que se mantienen constantes independientemente del número de usuarios o del uso del sistema.

| Rubro                     | Valor mensual (COP) |
|--------------------------|---------------------|
| Hosting (servidor web)   | 150,000             |
| Base de datos            | 100,000             |
| Mantenimiento del sistema| 500,000             |
| Dominio (prorrateado)    | 25,000              |
| **TOTAL**                | **775,000**         |

---

### Costos Variables

Los costos variables dependen directamente del uso del sistema, es decir, del número de usuarios o interacciones que se realicen dentro de la plataforma.

| Rubro                         | Valor por usuario (COP) |
|------------------------------|--------------------------|
| Consumo API IA (chatbot)     | 200                      |
| Almacenamiento de resultados | 100                      |
| Notificaciones (correo/WA)   | 50                       |

<img width="969" height="654" alt="image" src="https://github.com/user-attachments/assets/8a400559-9226-4c16-b3a2-4b86b638258c" />

---

# Sección 2. Riesgos

En esta sección se identifican, analizan y gestionan los riesgos asociados al desarrollo y operación del sistema. Esto permite anticipar posibles problemas y definir estrategias para mitigarlos.

---

## 2.1 Inventario de Riesgos

A continuación, se presentan los principales riesgos identificados para el proyecto, junto con una breve descripción de cada uno.

| Código | Riesgo                              | Descripción |
|--------|-------------------------------------|-------------|
| R1     | Falla del servidor                  | Interrupción del servicio por caída del servidor o problemas de infraestructura. |
| R2     | Filtración de datos clínicos        | Acceso no autorizado a información sensible de pacientes. |
| R3     | Interpretación incorrecta por IA    | El chatbot podría generar explicaciones mal interpretadas. |
| R4     | Dependencia de servicios externos   | Fallas en APIs externas que afecten funcionalidades clave. |
| R5     | Alto costo de uso de IA             | Incremento en costos operativos por uso de inteligencia artificial. |
| R6     | Error humano en ingreso de datos    | Registro incorrecto de resultados por parte del personal. |
| R7     | Baja adopción por parte de usuarios | Resistencia al uso del sistema por parte de pacientes o personal. |
| R8     | Ataques de seguridad (inyección)    | Intentos de manipulación del sistema mediante entradas maliciosas. |

---

## 2.2 Matriz de Probabilidad e Impacto

Los riesgos identificados se clasifican según su probabilidad de ocurrencia y el impacto que tendrían en el sistema.

| Riesgo | Probabilidad   | Impacto        | Nivel de Riesgo |
|--------|---------------|----------------|-----------------|
| R1     | Posible       | Crítico        | Alto            |
| R2     | Poco probable | Catastrófico   | Alto            |
| R3     | Posible       | Moderado       | Moderado        |
| R4     | Posible       | Moderado       | Moderado        |
| R5     | Muy probable  | Moderado       | Alto            |
| R6     | Posible       | Crítico        | Alto            |
| R7     | Posible       | Moderado       | Moderado        |
| R8     | Poco probable | Crítico        | Alto            |

La mayoría de los riesgos identificados se clasifican como moderados, lo que indica que, aunque pueden afectar el sistema, existen estrategias viables para su mitigación. Los riesgos más críticos están asociados a la seguridad de los datos clínicos y la disponibilidad del sistema.

---

## 2.3 Matriz RACI

La matriz RACI define el nivel de responsabilidad de cada rol dentro de las actividades de gestión de riesgos:

- **R (Responsible):** Responsable directo de ejecutar la tarea.
- **A (Accountable):** Responsable final que aprueba y responde por la tarea.
- **C (Consulted):** Persona que debe ser consultada antes de tomar decisiones.
- **I (Informed):** Persona que debe ser informada sobre el progreso o resultados.

| Actividad | PO | SM | TL | Equipo |
|----------|----|----|----|--------|
| Identificar riesgos | A | R | C | I |
| Analizar riesgos | C | R | A | I |
| Definir estrategias de mitigación | C | R | A | I |
| Implementar mitigaciones | I | C | A | R |
| Monitorear riesgos | A | R | C | I |

---

## 2.4 Estrategias de Mitigación

Para cada riesgo identificado, se definen estrategias que permiten reducir su probabilidad o impacto.

| Riesgo | Estrategia de Mitigación |
|--------|--------------------------|
| R1     | Uso de servicios cloud con alta disponibilidad. |
| R2     | Cifrado de datos y control de accesos. |
| R3     | Uso de disclaimers y limitación de respuestas del chatbot. |
| R4     | Implementación de mecanismos de respaldo (fallback). |
| R5     | Control de uso de APIs y caché de respuestas. |
| R6     | Validaciones y revisión de resultados antes de publicación. |
| R7     | Capacitación y diseño de interfaz intuitiva. |
| R8     | Sanitización de entradas y buenas prácticas de seguridad. |

---

# Sección 3. Protocolo de Pruebas de Usabilidad

Esta sección describe cómo se evaluará la facilidad de uso del sistema desde la perspectiva del usuario final, mediante la definición de tareas, hipótesis y métricas.

---

## 3.1 Tareas

Las siguientes tareas representan acciones reales que un paciente realizaría dentro de la plataforma:

- Registrarse e iniciar sesión en la plataforma.
- Navegar por el catálogo de servicios clínicos.
- Buscar un examen específico.
- Consultar requisitos de preparación usando el chat.
- Agendar una cita.
- Consultar resultados clínicos.
- Descargar resultados en PDF.
- Usar el chatbot para entender resultados.
- Identificar valores fuera de rango.

---

## 3.2 Hipótesis y Preguntas

### Hipótesis

- H1: Los usuarios podrán consultar resultados sin ayuda.
- H2: Los usuarios comprenderán las explicaciones del chatbot.
- H3: Los usuarios encontrarán fácilmente la información.
- H4: El flujo de agendamiento será intuitivo.
- H5: La navegación será clara y eficiente.

---

### Preguntas de Investigación

- ¿El usuario completa las tareas sin ayuda?
- ¿Cuánto tiempo tarda?
- ¿Entiende la información?
- ¿Identifica valores fuera de rango?
- ¿Considera útil el chatbot?

---

### Métricas de Evaluación

- Tiempo por tarea
- Tasa de éxito
- Número de errores
- Nivel de satisfacción (1 a 5)
- Solicitudes de ayuda

---

# Sección 4. Pruebas Automáticas de Software

Esta sección describe la estrategia de pruebas automáticas para garantizar la calidad del sistema.

---

## 4.1 Estrategia de Pruebas

| Funcionalidad                         | Tipo de Prueba | Justificación |
|--------------------------------------|----------------|---------------|
| Autenticación                        | Integración    | Validar conexión entre componentes. |
| Registro de pacientes                | Unitarias      | Validar reglas de negocio. |
| Consulta de resultados               | E2E            | Evaluar flujo completo. |
| Descarga de PDF                      | Integración    | Verificar generación de archivos. |
| Chatbot preparación                  | Escenarios     | Validar entradas de usuario. |
| Chatbot interpretación               | Escenarios     | Evaluar respuestas según resultados. |
| Agendamiento                         | E2E            | Validar flujo completo. |
| Filtros de búsqueda                  | Unitarias      | Validar funcionamiento individual. |

<img width="1600" height="858" alt="WhatsApp Image 2026-05-02 at 1 39 51 PM" src="https://github.com/user-attachments/assets/1ada94b7-1371-4961-b770-5f6b3db68308" />

---

## 4.2 Cobertura de Pruebas

Cada funcionalidad incluye:

- Camino feliz (Happy Path)
- Flujo alternativo o error

Esto garantiza una validación completa del comportamiento del sistema.

---

## 4.3 Tipos de Pruebas

- Unitarias
- Integración
- E2E
- Escenarios

<img width="1048" height="554" alt="image" src="https://github.com/user-attachments/assets/5534af70-ea88-44f0-9cd0-f6ed38ec4087" />
¿Que hace?
mockea el cursor SQL de FASIL y requests.get 
Esta relacionado con la Epica de Gestion de usuarios,pacientes,resultados clínicos

<img width="1050" height="554" alt="image" src="https://github.com/user-attachments/assets/95437619-53da-44a3-b73f-e204144dc9b1" />
| Clase | ¿Qué hace? / ¿Qué integra? |
|--------|-----------------------------|
| `AuthTests` | Login JWT: endpoint → view → DB → respuesta |
| `OTPTests` | Flujo OTP: request → cache → verify → JWT |
| `RoleManagementTests` | Permisos: rol admin vs paciente vs anónimo |
| `PacienteRegisterTests` | Registro: endpoint → serializer → `User` en DB |
| `ResultadoPacienteUserTests` | Registro: endpoint → serializer → `User` en DB |
| `ResultadoListPacienteUserTests` | `GET /api/resultados/` → DB → respuesta filtrada |
| `ResultadoListUnificadoTests` | `GET /api/resultados/` mezclando BD + FASIL (mockeado) |
| `ResultadoPDFFasilTests` | `GET /api/resultados/fasil-x/pdf/` → view → FASIL (mockeado) |

<img width="1047" height="557" alt="image" src="https://github.com/user-attachments/assets/3dde2811-e137-4d08-aa2f-16a2ed77f410" />
TEST DE CADA COMPONENTES DEL FRONTEND

---

## 4.4 Coherencia con HU

Las pruebas están alineadas con las historias de usuario, asegurando trazabilidad entre:

- Historias de usuario
- Criterios de aceptación
- Casos de prueba
- Pruebas automáticas

Esto permite validar tanto aspectos técnicos como la experiencia del usuario.
---
<img width="757" height="591" alt="image" src="https://github.com/user-attachments/assets/abbd5d63-4e12-41c3-b64f-1b473187dbb6" />
Reunión con cliente
---