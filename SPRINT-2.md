# Entregables – Sprint 2

---
# Sección 1. Finanzas

## 1.1 Presupuesto Pre-Operación

| Rubro                         | Unidad        | Costo Unitario (COP) | Cantidad | Subtotal (COP) |
|------------------------------|--------------|----------------------|----------|----------------|
| Personal (Desarrolladores)   | Mes          | 2,000,000            | 3        | 6,000,000      |
| Personal (Diseño UX/UI)      | Mes          | 1,500,000            | 1        | 1,500,000      |
| Equipos (Computadores)       | Unidad       | 3,000,000            | 2        | 6,000,000      |
| Licencias (API IA)           | Suscripción  | 200,000              | 3        | 600,000        |
| Activos Digitales (Dominio + Hosting) | Año | 300,000              | 1        | 300,000        |
| Transporte                   | Mes          | 100,000              | 3        | 300,000        |
| Publicidad inicial           | Campaña      | 500,000              | 1        | 500,000        |
| **TOTAL**                    |              |                      |          | **15,200,000** |

---

## 1.2 Presupuesto de la Operación

### Costos Fijos

| Rubro                     | Valor mensual (COP) |
|--------------------------|---------------------|
| Hosting (servidor web)   | 150,000             |
| Base de datos            | 100,000             |
| Mantenimiento del sistema| 500,000             |
| Dominio (prorrateado)    | 25,000              |
| **TOTAL**                | **775,000**         |

---

### Costos Variables

| Rubro                         | Valor por usuario (COP) |
|------------------------------|--------------------------|
| Consumo API IA (chatbot)     | 200                      |
| Almacenamiento de resultados | 100                      |
| Notificaciones (correo/WA)   | 50                       |

---

# Sección 2. Riesgos

## 2.1 Inventario de Riesgos

| Código | Riesgo                              | Descripción |
|--------|-------------------------------------|-------------|
| R1     | Falla del servidor                  | Interrupción del servicio por caída del servidor o problemas de infraestructura, impidiendo el acceso a la plataforma. |
| R2     | Filtración de datos clínicos        | Acceso no autorizado a información sensible de pacientes (resultados, datos personales). |
| R3     | Interpretación incorrecta por IA    | El chatbot podría generar explicaciones ambiguas o mal interpretadas por el paciente. |
| R4     | Dependencia de servicios externos   | Fallas en APIs externas (IA, WhatsApp, hosting) que afecten funcionalidades clave. |
| R5     | Alto costo de uso de IA             | Incremento en costos operativos debido al uso intensivo de APIs de inteligencia artificial. |
| R6     | Error humano en ingreso de datos    | El personal del laboratorio puede ingresar resultados incorrectos. |
| R7     | Baja adopción por parte de usuarios | Pacientes o personal no utilizan la plataforma por desconocimiento o resistencia al cambio. |
| R8     | Ataques de seguridad (inyección)    | Intentos de manipulación del sistema mediante entradas maliciosas (prompt injection, SQL injection). |

---

## 2.2 Matriz de Probabilidad e Impacto

| Riesgo | Probabilidad | Impacto       | Nivel de Riesgo |
|--------|-------------|--------------|-----------------|
| R1     | Posible     | Crítico       | Alto            |
| R2     | Poco probable | Catastrófico | Alto            |
| R3     | Posible     | Moderado      | Moderado        |
| R4     | Posible     | Moderado      | Moderado        |
| R5     | Muy probable| Moderado      | Alto            |
| R6     | Posible     | Crítico       | Alto            |
| R7     | Posible     | Moderado      | Moderado        |
| R8     | Poco probable | Crítico     | Alto            |

La mayoría de los riesgos identificados se clasifican como moderados, lo que indica que aunque pueden afectar el sistema, existen estrategias viables para su mitigación.

Los riesgos más críticos están asociados a la seguridad de los datos clínicos y la disponibilidad del sistema, los cuales requieren especial atención debido a su impacto en la confianza del usuario y el cumplimiento normativo.

---

## 2.3 Matriz RACI

| Actividad                         | PO | SM | TL | Equipo |
|----------------------------------|----|----|----|--------|
| Identificar riesgos              | A  | R  | C  | I      |
| Analizar riesgos                 | C  | R  | A  | I      |
| Definir estrategias de mitigación| C  | R  | A  | I      |
| Implementar mitigaciones         | I  | C  | A  | R      |
| Monitorear riesgos               | A  | R  | C  | I      |

---

## 2.4 Estrategias de Mitigación

| Riesgo | Estrategia de Mitigación |
|--------|--------------------------|
| R1     | Uso de servicios cloud con alta disponibilidad y monitoreo continuo del servidor. |
| R2     | Implementar cifrado de datos, autenticación segura y control de accesos por roles. |
| R3     | Incluir disclaimers obligatorios y limitar respuestas del chatbot a información educativa. |
| R4     | Definir mecanismos de fallback y uso de servicios alternativos en caso de fallos. |
| R5     | Implementar caché y límites de uso de la API para controlar costos. |
| R6     | Validaciones en el sistema y revisión por parte del personal antes de publicar resultados. |
| R7     | Diseñar interfaz intuitiva y capacitar a usuarios sobre el uso del sistema. |
| R8     | Sanitización de entradas y uso de buenas prácticas de seguridad en backend. |

---

# Sección 3. Protocolo de Pruebas de Usabilidad
---

## 3.1 Tareas
Las siguientes tareas representan acciones reales que un usuario final (paciente) realizaría dentro de la plataforma:

1. Registrarse e iniciar sesión en la plataforma.
2. Navegar por el catálogo de servicios clínicos.
3. Buscar un examen específico utilizando el buscador.
4. Consultar los requisitos de preparación de un examen usando el chat.
5. Agendar una cita a través del flujo guiado.
6. Acceder al módulo de resultados clínicos.
7. Consultar un resultado específico.
8. Descargar el resultado en formato PDF.
9. Utilizar el chatbot para entender un resultado clínico.
10. Identificar si un valor está fuera del rango normal.
---

## 3.2 Hipótesis y Preguntas

### Hipótesis

- H1: Los usuarios podrán consultar sus resultados clínicos sin necesidad de ayuda externa.
- H2: Los usuarios comprenderán la explicación de los resultados proporcionada por el chatbot.
- H3: Los usuarios podrán encontrar fácilmente los requisitos de preparación para un examen.
- H4: El flujo de agendamiento será intuitivo y no generará confusión.
- H5: La navegación general del sistema será clara y eficiente.

---

### Preguntas de Investigación

- ¿El usuario logra completar las tareas sin ayuda?
- ¿Cuánto tiempo tarda en consultar un resultado?
- ¿El usuario entiende la información presentada?
- ¿El usuario logra identificar valores fuera de rango?
- ¿El usuario considera útil el chatbot?
- ¿Se presentan errores o confusión durante la navegación?

---

### Métricas de Evaluación

- Tiempo promedio por tarea (en segundos)
- Tasa de éxito (% de tareas completadas)
- Número de errores por tarea
- Nivel de satisfacción del usuario (escala 1 a 5)
- Número de veces que el usuario solicita ayuda

---

# Sección 4. Pruebas Automáticas de Software

## 4.1 Estrategia de Pruebas

| Funcionalidad                         | Tipo de Prueba | Justificación |
|--------------------------------------|----------------|---------------|
| Autenticación de usuarios (login)    | Integración    | Permite validar la correcta comunicación entre frontend, backend y base de datos. |
| Registro de pacientes                | Unitarias      | Se validan reglas específicas como campos obligatorios y formato de datos. |
| Consulta de resultados clínicos      | E2E            | Se evalúa el flujo completo desde login hasta visualización del resultado. |
| Descarga de resultados en PDF        | Integración    | Verifica la correcta generación y entrega del archivo. |
| Chatbot de preparación de exámenes   | Escenarios     | Permite validar distintos tipos de entradas del usuario (lenguaje natural). |
| Chatbot de interpretación            | Escenarios     | Evalúa respuestas ante distintos valores (normal, alto, bajo). |
| Agendamiento de citas                | E2E            | Valida el flujo completo desde selección hasta redirección a sistema externo. |
| Filtros de búsqueda de exámenes      | Unitarias      | Verifica que los filtros funcionen correctamente de forma independiente. |

---

## 4.2 Cobertura de Pruebas

Cada funcionalidad del sistema cuenta con al menos dos tipos de pruebas:

- **Camino feliz (Happy Path):** valida el funcionamiento correcto del sistema bajo condiciones normales.
- **Flujos alternativos o de error:** valida el comportamiento ante entradas incorrectas, fallos o condiciones no esperadas.

Ejemplos:

- Login:
  - Correcto: usuario inicia sesión exitosamente.
  - Error: credenciales incorrectas.

- Consulta de resultados:
  - Correcto: paciente visualiza sus resultados.
  - Error: usuario sin permisos intenta acceder.

- Chatbot:
  - Correcto: reconoce examen y responde adecuadamente.
  - Error: no reconoce el examen y sugiere alternativas.
---

## 4.3 Tipos de Prueba que puedes usar

- **Unitarias:** validan funciones individuales del sistema.
- **Integración:** verifican la interacción entre componentes.
- **E2E (End-to-End):** prueban flujos completos del sistema.
- **Escenarios:** evalúan comportamientos del sistema ante diferentes entradas del usuario.

---

## 4.4 Coherencia con HU

Las pruebas automáticas definidas están directamente relacionadas con las historias de usuario del Sprint 1, asegurando que cada funcionalidad implementada sea validada de acuerdo con sus criterios de aceptación.

De esta forma, se garantiza la trazabilidad entre:
- Historia de usuario
- Criterios de aceptación
- Casos de prueba manuales
- Pruebas automáticas

Las pruebas automáticas complementan las pruebas manuales, permitiendo validar aspectos técnicos del sistema, mientras que las pruebas manuales se enfocan en la experiencia del usuario.

---
