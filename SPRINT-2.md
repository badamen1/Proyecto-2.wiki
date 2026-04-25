# Checklist de Entregables – Sprint 2

Este documento describe **qué debes hacer en cada sección** del Sprint 2.  
Usa esto como guía para ir completando la Wiki del proyecto.

---

# 4. Finanzas

## 4.1 Presupuesto Pre-Operación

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

## 4.2 Presupuesto de la Operación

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

# 5. Riesgos

## 5.1 Inventario de Riesgos

## 5.1 Inventario de Riesgos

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

## 5.2 Matriz de Probabilidad e Impacto

## 5.2 Matriz de Probabilidad e Impacto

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

## 5.3 Matriz RACI

| Actividad                         | PO | SM | TL | Equipo |
|----------------------------------|----|----|----|--------|
| Identificar riesgos              | A  | R  | C  | I      |
| Analizar riesgos                 | C  | R  | A  | I      |
| Definir estrategias de mitigación| C  | R  | A  | I      |
| Implementar mitigaciones         | I  | C  | A  | R      |
| Monitorear riesgos               | A  | R  | C  | I      |

---

## 5.4 Estrategias de Mitigación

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

# 6. Protocolo de Pruebas de Usabilidad

⚠️ IMPORTANTE: Solo se planea, NO se ejecuta.

---

## 6.1 Tareas

### ¿Qué debes hacer?

- Definir tareas que realizará el usuario en la prueba

Ejemplos:
- Consultar un resultado
- Buscar un examen
- Usar el chatbot

Debes asegurarte:
- Que sean claras
- Que representen acciones reales del usuario

---

## 6.2 Hipótesis y Preguntas

### ¿Qué debes hacer?

- Definir hipótesis, por ejemplo:
  - “El usuario podrá consultar sus resultados sin ayuda”

- Definir preguntas de investigación:
  - ¿El usuario entiende los resultados?
  - ¿Encuentra fácilmente la información?

- Definir métricas:
  - Tiempo de ejecución
  - Errores
  - Tasa de éxito
  - Satisfacción

---

# 7. Pruebas Automáticas de Software

## 7.1 Estrategia de Pruebas

### ¿Qué debes hacer?

- Crear una tabla con:

Columnas:
- Funcionalidad
- Tipo de prueba
- Justificación

---

## 7.2 Cobertura de Pruebas

Debes asegurar:

- Cada funcionalidad tenga mínimo:
  - 1 prueba de camino feliz (happy path)
  - 1 prueba de error o alternativa

---

## 7.3 Tipos de Prueba que puedes usar

- Unitarias (funciones)
- Integración (componentes)
- E2E (flujo completo)
- Performance
- Escenarios

---

## 7.4 Coherencia con HU

Debes garantizar:

- Que las pruebas automáticas:
  - Estén relacionadas con historias de usuario
  - Coincidan con criterios de aceptación
  - Complementen las pruebas manuales

---
