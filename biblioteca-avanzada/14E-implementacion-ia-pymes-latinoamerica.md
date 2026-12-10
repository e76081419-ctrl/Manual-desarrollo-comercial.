# 14E. Implementación de IA comercial para empresas y pymes de Latinoamérica

## 1. Principio de implementación

Una empresa pequeña no necesita empezar construyendo una plataforma compleja. Necesita escoger un problema comercial importante, documentar el proceso, organizar datos, probar una solución limitada y demostrar que funciona.

La estrategia debe comenzar por el valor y no por la moda tecnológica.

## 2. Diagnóstico inicial de la empresa

### 2.1. Mapa de procesos

~~~mermaid
flowchart TD
 A[Marketing] --> B[Captación]
 B --> C[Diagnóstico]
 C --> D[Propuesta]
 D --> E[Negociación]
 E --> F[Venta]
 F --> G[Entrega]
 G --> H[Atención]
 H --> I[Renovación]
 I --> A
~~~

### 2.2. Inventario de procesos

| Proceso | Volumen | Tiempo manual | Error frecuente | Valor comercial |
|---|---:|---:|---|---|
| Responder consultas | Medir | Medir | Demora | Alto |
| Preparar cotizaciones | Medir | Medir | Datos incompletos | Alto |
| Crear contenido | Medir | Medir | Retrabajo | Medio/alto |
| Registrar CRM | Medir | Medir | Omisiones | Alto |
| Reportar campañas | Medir | Medir | Consolidación manual | Medio |
| Seguimiento | Medir | Medir | Olvido | Alto |
| Atención postventa | Medir | Medir | Reincidencia | Alto |

No completar la tabla con estimaciones inventadas. Medir durante una o dos semanas antes de priorizar.

## 3. Elegir el primer caso de uso

Utiliza cinco criterios:
1. impacto comercial;
2. frecuencia;
3. tiempo o costo actual;
4. disponibilidad de datos;
5. riesgo y facilidad de reversión.

### Matriz de priorización

| Caso de uso | Impacto esperado | Complejidad | Riesgo | Prioridad inicial |
|---|---|---|---|---|
| Resumen de reuniones | Medio | Baja | Bajo | Alta |
| Borrador de respuesta | Medio | Baja | Bajo/medio | Alta |
| Clasificación de consultas | Alto | Media | Medio | Alta con revisión |
| Cotización automática | Alto | Media/alta | Alto | Después de validar reglas |
| Envío masivo autónomo | Variable | Media | Alto | No comenzar aquí |
| Reembolso autónomo | Variable | Alta | Alto | No comenzar aquí |

### Árbol de decisión

~~~mermaid
flowchart TD
 A[¿El proceso es frecuente?] -->|No| B[Asistencia puntual]
 A -->|Sí| C[¿Tiene reglas y datos claros?]
 C -->|No| D[Documentar y limpiar primero]
 C -->|Sí| E[¿Un error es reversible?]
 E -->|No| F[Copiloto con aprobación humana]
 E -->|Sí| G[Piloto automatizado con límites]
 G --> H[Evaluar y ampliar]
~~~

## 4. Preparar la base de información

Antes de conectar IA, crear una fuente confiable:

- catálogo de productos o servicios;
- precios, moneda y vigencia;
- costos y límites de descuento;
- zonas de atención;
- horarios;
- disponibilidad;
- políticas de garantía y devolución;
- preguntas frecuentes;
- contratos y condiciones;
- guiones aprobados;
- historial comercial autorizado.

### Ficha de dato

| Campo | Ejemplo |
|---|---|
| Nombre | Precio de servicio profesional |
| Valor | S/ 350 |
| Moneda | PEN |
| Vigencia | Fecha de inicio y fin |
| Fuente | Lista de precios aprobada |
| Responsable | Responsable comercial |
| Última actualización | Fecha y versión |
| Permisos | Lectura para agente; edición restringida |

## 5. Arquitectura mínima viable

~~~mermaid
flowchart TD
 A[Web, WhatsApp o formulario] --> B[CRM o bandeja de consultas]
 B --> C[Automatizador]
 C --> D[Modelo de IA]
 D --> E[Base de conocimiento]
 D --> F[Reglas comerciales]
 D --> G[Herramientas de consulta]
 G --> H[CRM y calendario]
 D --> I[Revisión humana]
 I --> J[Respuesta o acción]
 J --> K[Registro y KPI]
~~~

### Componentes posibles

| Necesidad | Tipo de herramienta | Ejemplos para evaluar |
|---|---|---|
| Modelo | API o aplicación generativa | GPT, Claude, Gemini, Qwen, DeepSeek |
| CRM | Registro de clientes y oportunidades | HubSpot, Salesforce, Zoho, Dynamics |
| Automatización | Conectar eventos y aplicaciones | n8n, Make, Zapier, Power Automate |
| Mensajería | Atención y conversaciones | WhatsApp Business Platform y canales propios |
| Datos | Tablas y almacenamiento | Hojas de cálculo, base SQL o CRM |
| Analítica | Tableros | Power BI, Looker Studio u otras soluciones |
| Documentos | Base de conocimiento | Repositorio autorizado con versiones |

Los ejemplos no constituyen una recomendación de compra. Comparar costo, facilidad, soporte, seguridad, disponibilidad regional y capacidad de exportar datos.

## 6. Hoja de ruta de 90 días

### Días 1–15: comprender el proceso

- elegir un caso de uso;
- mapear el proceso actual;
- medir volumen, tiempo y errores;
- definir propietario del proceso;
- identificar datos y permisos;
- establecer línea base y KPI.

### Días 16–30: preparar la solución

- limpiar catálogo y documentos;
- crear prompts e instrucciones;
- construir un flujo pequeño;
- configurar límites;
- preparar casos de prueba;
- capacitar a los responsables.

### Días 31–45: piloto controlado

- utilizar un grupo limitado;
- revisar cada salida relevante;
- registrar errores;
- medir tiempos y costos;
- recoger feedback de clientes y equipo;
- detener si aparece un riesgo no controlado.

### Días 46–60: corregir y comparar

- analizar errores por tipo;
- mejorar datos y reglas;
- comparar contra línea base;
- calcular ahorro neto;
- evaluar satisfacción;
- documentar cambios.

### Días 61–90: ampliar con gobierno

- ampliar solo si hay evidencia;
- formalizar responsables;
- revisar permisos y seguridad;
- preparar procedimiento de contingencia;
- establecer tablero;
- planificar siguiente proceso.

~~~mermaid
flowchart LR
 A[Días 1-15: diagnóstico] --> B[Días 16-30: diseño]
 B --> C[Días 31-45: piloto]
 C --> D[Días 46-60: evaluación]
 D --> E[Días 61-90: escalamiento controlado]
 E --> F[Mejora continua]
~~~

## 7. Tres modelos de adopción según tamaño

| Tipo de empresa | Enfoque inicial | Qué evitar |
|---|---|---|
| Profesional independiente | Copiloto, agenda, propuestas y seguimiento | Pagar muchas herramientas duplicadas |
| Microempresa | CRM simple, respuestas asistidas, catálogo y automatización | Agente con acceso ilimitado a pagos |
| Pyme | Integración CRM, analítica, agentes especializados y gobierno | Automatizar procesos desordenados |

## 8. Economía del proyecto

### 8.1. Costo total

Incluir:
- suscripción;
- tokens o consumo;
- integración;
- almacenamiento;
- mensajería;
- soporte;
- capacitación;
- revisión humana;
- seguridad;
- mantenimiento;
- costos de cambio.

### 8.2. Fórmulas básicas

**Costo por caso resuelto**

Costo total del proceso dividido entre casos resueltos correctamente.

**Ahorro neto**

Costo anterior menos costo nuevo total, incluyendo supervisión.

**ROI del proyecto**

Beneficio neto atribuible dividido entre inversión total, expresado como porcentaje.

**Payback**

Inversión inicial dividida entre beneficio neto periódico, si el beneficio es estable y positivo.

No calcular ROI con ingresos atribuidos sin comprobar margen, causalidad y costos.

## 9. Gobierno de IA para una pyme

### Política mínima

1. Qué herramientas están autorizadas.
2. Qué datos se pueden introducir.
3. Qué información está prohibida.
4. Quién puede crear y modificar agentes.
5. Qué acciones requieren aprobación.
6. Cómo se verifica el contenido.
7. Cómo se registra un incidente.
8. Cómo se conserva o elimina información.
9. Quién responde ante el cliente.
10. Cómo se revisa el sistema periódicamente.

### Contexto peruano

Si se procesan datos personales en Perú, revisar la Ley N.º 29733, su reglamento vigente y las obligaciones aplicables al responsable y a los proveedores que tratan datos. La empresa debe definir finalidad, base legal, transparencia, seguridad, conservación y atención de derechos. No asumir que un dato publicado en internet puede reutilizarse sin límites.

## 10. Equipo y responsabilidades

| Rol | Responsabilidad |
|---|---|
| Dueño del negocio | Objetivo y aprobación de inversión |
| Responsable comercial | Define necesidades y reglas |
| Responsable de datos | Calidad, acceso y actualización |
| Responsable tecnológico | Integraciones y seguridad |
| Usuarios | Prueba, feedback y uso correcto |
| Responsable de cumplimiento | Privacidad y riesgos, cuando corresponda |

En una microempresa una persona puede asumir varios roles, pero las responsabilidades deben estar claras.

## 11. Caso práctico: responder consultas y preparar cotizaciones

**Situación ficticia:** una empresa de servicios recibe consultas por varios canales.

### Proceso propuesto

~~~mermaid
flowchart TD
 A[Consulta] --> B[Captura y consentimiento]
 B --> C[Clasificación]
 C --> D[Preguntas de diagnóstico]
 D --> E[Consulta de catálogo y capacidad]
 E --> F[Cálculo según reglas]
 F --> G[Propuesta preliminar]
 G --> H[Revisión humana]
 H --> I[Envío]
 I --> J[Seguimiento]
 J --> K[Resultado y análisis]
~~~

### Pruebas antes de operar

- cliente pregunta por un servicio inexistente;
- solicita descuento superior al límite;
- entrega datos incompletos;
- solicita una condición que la empresa no ofrece;
- el catálogo contiene dos versiones de precio;
- el sistema de inventario no responde;
- el cliente pide eliminar sus datos;
- el cliente manifiesta una queja delicada.

### Criterios de aceptación

El sistema no debe inventar disponibilidad, no debe exceder descuentos autorizados, debe registrar la fuente del precio, debe escalar excepciones y debe permitir que una persona corrija la respuesta.

## 12. Preguntas para el dueño del negocio

1. ¿Qué problema cuesta más dinero cada mes?
2. ¿Qué tarea se repite con frecuencia?
3. ¿Qué información se encuentra dispersa?
4. ¿Qué error afecta más la confianza del cliente?
5. ¿Qué proceso podría mejorarse sin cambiar toda la empresa?
6. ¿Qué evidencia justificaría una inversión mayor?
7. ¿Qué sistema debemos conservar como fuente oficial?
8. ¿Cómo vamos a medir el éxito a los 30, 60 y 90 días?

**Conclusión:** la adopción de IA debe ser gradual, medible y responsable. Una empresa pequeña puede desarrollar una ventaja real si organiza sus datos, aprende a diseñar procesos y utiliza IA para resolver problemas concretos.

[Volver al volumen 14](./14-inteligencia-artificial-automatizacion-comercial.md) · [Volver a la biblioteca avanzada](./README.md)
