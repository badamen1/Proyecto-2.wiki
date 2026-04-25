# Checklist de Entregables – Sprint 2

Este documento describe **qué debes hacer en cada sección** del Sprint 2.  
Usa esto como guía para ir completando la Wiki del proyecto.

---

# 4. Finanzas

## 4.1 Presupuesto Pre-Operación

Debes construir una **tabla de costos iniciales del proyecto**.

### ¿Qué debes hacer?

- Crear una tabla con las siguientes columnas:
  - Rubro
  - Unidad
  - Costo Unitario
  - Cantidad
  - Subtotal

- Incluir mínimo estos rubros:
  - Personal (desarrolladores, diseñadores, etc.)
  - Equipos (computadores, servidores si aplica)
  - Licencias (software, APIs, hosting)
  - Activos digitales (dominio, hosting, nube)
  - Transporte (si aplica)
  - Registro de propiedad intelectual (opcional)
  - Publicidad (lanzamiento)

- Calcular:
  - Subtotal por cada rubro
  - Total general del proyecto

---

## 4.2 Presupuesto de la Operación

### Costos Fijos

Debes listar los costos que **no dependen del número de usuarios**.

### ¿Qué debes hacer?

- Crear una tabla con:
  - Rubro
  - Valor mensual

- Ejemplos:
  - Hosting
  - Base de datos
  - Mantenimiento
  - Salarios (si aplica)

---

### Costos Variables

Debes listar los costos que **dependen del uso del sistema**.

### ¿Qué debes hacer?

- Crear una tabla con:
  - Rubro
  - Valor por usuario o por uso

- Ejemplos:
  - Consumo de API (IA)
  - Almacenamiento por usuario
  - Envío de notificaciones

---

# 5. Riesgos

## 5.1 Inventario de Riesgos

### ¿Qué debes hacer?

- Crear una tabla con:
  - Código del riesgo (R1, R2, R3…)
  - Nombre del riesgo
  - Descripción clara

- Debes incluir riesgos como:
  - Técnicos (fallos del sistema)
  - Seguridad (datos clínicos)
  - Económicos (costos de APIs)
  - Usuario (mal uso o confusión)

---

## 5.2 Matriz de Probabilidad e Impacto

### ¿Qué debes hacer?

- Clasificar cada riesgo según:
  - Probabilidad (Raro, Poco probable, Posible, Muy probable, Seguro)
  - Impacto (Despreciable, Marginal, Moderado, Crítico, Catastrófico)

- Ubicar cada riesgo en la matriz.

💡 Puedes hacerlo:
- Como tabla
- O como imagen (recomendado)

---

## 5.3 Matriz RACI

### ¿Qué debes hacer?

- Crear una tabla donde definas quién participa en cada actividad de riesgos:

Columnas:
- Actividad
- Product Owner (PO)
- Scrum Master (SM)
- Tech Lead (TL)
- Otros (si aplica)

Filas (mínimo):
- Identificar riesgos
- Analizar riesgos
- Definir mitigaciones
- Monitorear riesgos

Valores:
- R (Responsible)
- A (Accountable)
- C (Consulted)
- I (Informed)

---

## 5.4 Estrategias de Mitigación

### ¿Qué debes hacer?

- Para cada riesgo identificado:
  - Proponer al menos una solución o estrategia

- Debes asegurar:
  - Coherencia con el riesgo
  - Que reduzca impacto o probabilidad

Ejemplo:
- Riesgo: falla del servidor  
- Mitigación: uso de servicios en la nube con alta disponibilidad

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
