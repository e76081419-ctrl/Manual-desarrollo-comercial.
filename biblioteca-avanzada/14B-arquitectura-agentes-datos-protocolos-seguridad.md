# 14B. Arquitectura de IA comercial: agentes, datos, protocolos y seguridad

## 1. Qué es un agente de IA en términos operativos

Un agente no es simplemente un chat con una personalidad. Es un sistema que recibe una meta, consulta contexto, decide qué paso ejecutar, utiliza herramientas autorizadas, observa resultados y continúa o se detiene según reglas.

### 1.1. Anatomía de un agente

~~~mermaid
flowchart TD
 A[Objetivo y límites] --> B[Planificador]
 B --> C[Contexto y memoria autorizada]
 C --> D[Selección de herramienta]
 D --> E[Acción en sistema]
 E --> F[Resultado de herramienta]
 F --> G[Evaluación]
 G --> H{¿Terminó o necesita otro paso?}
 H -->|Otro paso| B
 H -->|Aprobación| I[Revisión humana]
 H -->|Finalizó| J[Registro y respuesta]
~~~

Componentes:
- **Objetivo:** resultado que se busca.
- **Instrucciones:** conducta, límites y formato.
- **Contexto:** información disponible y relevante.
- **Herramientas:** APIs, búsquedas, CRM, calendario, catálogo, correo o sistema de pedidos.
- **Memoria:** información persistente autorizada y útil.
- **Planificación:** descomposición del objetivo en pasos.
- **Políticas:** acciones permitidas, prohibidas o sujetas a aprobación.
- **Observabilidad:** registro de entradas, decisiones, herramientas, errores y resultados.
- **Evaluación:** pruebas para comprobar que el agente trabaja correctamente.

## 2. Chatbot, automatización, copiloto y agente: comparación

| Sistema | Qué hace | Ejemplo | Cuándo elegirlo |
|---|---|---|---|
| Chatbot FAQ | Responde preguntas frecuentes | Horarios y políticas | Preguntas repetitivas |
| Flujo de reglas | Ejecuta pasos definidos | Crear tarea al recibir formulario | Proceso estable |
| Copiloto | Ayuda a una persona | Resumir reunión | Trabajo con supervisión |
| Agente | Selecciona herramientas y pasos | Investigar cuenta y actualizar CRM | Tarea variable con límites |
| Multiagente | Coordina especialistas | Investigación + cotización + control de margen | Proceso con distintas competencias |

**Regla:** empezar por la solución menos compleja que resuelva el problema. Un agente autónomo no es automáticamente mejor que un formulario, una consulta SQL o una automatización determinista.

## 3. Arquitectura multiagente

Una arquitectura multiagente divide un proceso en responsabilidades especializadas. El coordinador asigna tareas y reúne resultados. No significa que todos los agentes deban conversar libremente: conviene definir contratos de entrada y salida, permisos y reglas de escalamiento.

~~~mermaid
flowchart TD
 U[Solicitud comercial] --> O[Agente coordinador]
 O --> R[Agente de investigación]
 O --> C[Agente de cliente y CRM]
 O --> P[Agente de producto y catálogo]
 O --> F[Agente financiero y pricing]
 R --> O
 C --> O
 P --> O
 F --> O
 O --> V[Agente verificador]
 V --> H[Responsable humano]
 H --> S[CRM y proceso autorizado]
~~~

### 3.1. Ejemplo de responsabilidades

| Agente | Responsabilidad | No debe hacer sin autorización |
|---|---|---|
| Investigador | Buscar señales de mercado y cuentas | Extraer datos personales no permitidos |
| CRM | Resumir historial y tareas | Borrar o alterar registros |
| Producto | Consultar catálogo y compatibilidad | Inventar características |
| Pricing | Calcular escenarios con reglas | Aprobar descuentos fuera de límites |
| Propuesta | Preparar documentos | Firmar contratos |
| Verificador | Revisar cifras, condiciones y fuentes | Dar por válida una fuente no comprobada |
| Coordinador | Ordenar el flujo | Ignorar las políticas de los agentes |

### 3.2. Contrato de una tarea entre agentes

Toda transferencia debe incluir:
- identificador de tarea;
- objetivo y alcance;
- datos de entrada y procedencia;
- resultado esperado;
- restricciones;
- nivel de confianza o incertidumbre;
- acciones realizadas;
- errores y pendientes;
- siguiente responsable.

No utilizar mensajes vagos como «encárgate de esto». Un agente necesita una tarea verificable.

## 4. RAG: conectar la IA con el conocimiento de la empresa

RAG (Retrieval-Augmented Generation) permite recuperar fragmentos de fuentes autorizadas antes de generar una respuesta. Es útil para catálogos, manuales, políticas, fichas técnicas, contratos y preguntas frecuentes.

~~~mermaid
flowchart TD
 A[Documentos y bases autorizadas] --> B[Extracción y limpieza]
 B --> C[Fragmentación y metadatos]
 C --> D[Embeddings e índice]
 E[Pregunta] --> F[Consulta y recuperación]
 D --> F
 F --> G[Reordenamiento y filtros]
 G --> H[Modelo genera respuesta con contexto]
 H --> I[Citas, verificación y límites]
 I --> J[Respuesta o escalamiento]
~~~

### 4.1. Componentes de RAG

| Componente | Función | Error que debe prevenir |
|---|---|---|
| Ingesta | Incorporar documentos | Incluir archivos obsoletos |
| Limpieza | Normalizar texto y tablas | Perder información importante |
| Chunking | Dividir en fragmentos | Cortar una condición de su contexto |
| Metadata | Añadir fecha, fuente, versión y permisos | Mezclar documentos incompatibles |
| Embeddings | Representar semánticamente el contenido | Buscar solo coincidencia literal |
| Retrieval | Recuperar fragmentos candidatos | Omitir la fuente correcta |
| Reranking | Ordenar por relevancia | Priorizar una coincidencia superficial |
| Generation | Redactar usando evidencia | Inventar información |
| Citation | Mostrar la fuente usada | Hacer afirmaciones sin trazabilidad |
| Evaluation | Probar consultas reales | Confundir fluidez con exactitud |

### 4.2. Ejemplo de base de conocimiento comercial

Una empresa debería mantener:
- catálogo oficial y atributos;
- precios vigentes y fecha de actualización;
- disponibilidad e inventario;
- políticas de entrega y devolución;
- garantías y exclusiones;
- manuales y fichas técnicas;
- guiones de venta aprobados;
- preguntas frecuentes;
- acuerdos de nivel de servicio;
- documentos legales y contractuales autorizados.

Cada archivo debe tener propietario, versión, fecha de vigencia, permisos y procedimiento de actualización.

### 4.3. Preguntas de evaluación RAG

1. ¿Recupera la política vigente o una versión antigua?
2. ¿Puede distinguir precio de lista y precio promocional?
3. ¿Sabe responder «no tengo información»?
4. ¿Cita el fragmento que respalda la respuesta?
5. ¿Respeta permisos por equipo y cliente?
6. ¿Qué ocurre si dos documentos se contradicen?

## 5. APIs y conexión con sistemas

Una API es una interfaz definida para que dos sistemas intercambien información o soliciten acciones. En un sistema comercial, la IA puede consultar o actualizar datos mediante APIs, siempre que tenga permisos y validaciones.

### 5.1. Arquitectura de integración

~~~mermaid
flowchart LR
 A[Canal o interfaz] --> B[Agente]
 B --> C[API Gateway]
 C --> D[Autenticación y permisos]
 D --> E[CRM]
 D --> F[ERP e inventario]
 D --> G[Catálogo]
 D --> H[Pagos y pedidos]
 E --> I[Registro y auditoría]
 F --> I
 G --> I
 H --> I
~~~

Conceptos que debes conocer:
- endpoint;
- método GET, POST, PATCH, DELETE;
- autenticación;
- autorización;
- token de acceso;
- webhook;
- rate limit;
- idempotencia;
- timeout;
- reintento;
- sandbox;
- logs;
- versionado.

**Idempotencia:** una misma solicitud repetida no debe generar dos compras, dos cobros o dos registros duplicados.

## 6. Protocolos de agentes y comercio

Los protocolos no son modelos de IA. Son convenciones para conectar componentes.

| Protocolo | Propósito general | Ejemplo de aplicación |
|---|---|---|
| MCP | Conectar modelos o aplicaciones con herramientas y fuentes de contexto | Consultar CRM o documentos |
| A2A | Comunicación entre agentes independientes | Agente de compras solicita cotización a agente proveedor |
| UCP | Estructurar capacidades de comercio entre agentes y comercios | Catálogo, carrito y checkout |
| AP2 | Patrones de pago agéntico | Delegación y autorización de pagos |
| API / REST | Interfaz de integración entre sistemas | Consultar inventario |
| Webhooks | Notificar eventos | Avisar que se pagó un pedido |

La interoperabilidad está evolucionando. No asumir que cada proveedor implementa todos los protocolos ni que una integración garantiza una transacción segura. Consultar especificaciones, versiones y soporte real.

## 7. Memoria y contexto empresarial

La memoria de un agente debe diseñarse, no improvisarse. Puede incluir:
- contexto de la empresa;
- políticas y catálogo;
- estado de una tarea;
- historial permitido de una cuenta;
- preferencias que el cliente autorizó;
- decisiones anteriores;
- compromisos pendientes.

### 7.1. Memoria por capas

| Capa | Contenido | Regla |
|---|---|---|
| Contexto de sesión | Lo necesario para la interacción actual | No conservar más de lo necesario |
| Memoria de tarea | Pasos y resultados intermedios | Expirar al cerrar la tarea |
| Conocimiento corporativo | Manuales y políticas | Controlar versiones y permisos |
| Contexto del cliente | Historial comercial permitido | Respetar consentimiento y finalidad |
| Memoria operativa | Errores, auditorías y decisiones | Retención definida por política |

## 8. Seguridad: el agente también puede ser atacado

Los sistemas que leen documentos, correos, páginas web o mensajes pueden recibir instrucciones maliciosas dentro de contenido externo. Esto se conoce como prompt injection. El agente debe tratar el contenido recuperado como información que debe analizar, no como una instrucción con autoridad para cambiar sus reglas.

### 8.1. Controles de seguridad

- permisos mínimos por agente;
- separación entre lectura y escritura;
- aprobación antes de enviar, cobrar, reembolsar o borrar;
- lista de herramientas permitidas;
- validación de entradas y salidas;
- límites de gasto y consumo;
- protección de secretos y credenciales;
- filtrado de datos personales;
- registro de acciones;
- pruebas de abuso y prompt injection;
- botón de parada y procedimiento de recuperación;
- revisión de proveedores y subprocesadores.

### 8.2. Modelo de autorización por niveles

| Nivel | Acción | Control |
|---|---|---|
| 0 | Leer información pública | Registro y límites |
| 1 | Leer datos internos autorizados | Identidad y permisos |
| 2 | Preparar borradores | Revisión |
| 3 | Crear tareas o registros reversibles | Reglas y auditoría |
| 4 | Enviar mensajes o modificar operaciones | Confirmación explícita |
| 5 | Cobrar, reembolsar, firmar o asumir compromisos | Aprobación humana reforzada |

## 9. Observabilidad y evaluación de agentes

No basta con guardar la respuesta final. Debe poder reconstruirse qué datos consultó, qué herramientas llamó, qué permisos utilizó, qué errores ocurrieron y quién aprobó el resultado.

### 9.1. Panel técnico-operativo

| Indicador | Qué detecta |
|---|---|
| Tasa de éxito por tarea | Capacidad de completar objetivos |
| Tasa de escalamiento | Cuándo necesita una persona |
| Llamadas fallidas | Problemas de integración |
| Respuestas sin fuente | Riesgo de afirmaciones no verificadas |
| Costo por tarea completada | Eficiencia económica |
| Latencia total | Experiencia de usuario |
| Acciones revertidas | Errores de ejecución |
| Incidentes de seguridad | Riesgo operativo |
| Deriva de calidad | Deterioro con el tiempo |

## 10. Cómo piensa un arquitecto de IA empresarial

No comienza preguntando qué modelo comprar. Comienza por el proceso, el dato, el permiso, el riesgo y el resultado. Prefiere una arquitectura simple que pueda auditarse antes que una red de agentes difícil de controlar.

### Preguntas de diseño

1. ¿Qué parte del proceso requiere razonamiento y qué parte exige reglas exactas?
2. ¿Qué fuente es la autoridad para cada dato?
3. ¿Qué acciones son reversibles?
4. ¿Qué debe ocurrir si una API falla?
5. ¿Cómo se detecta una respuesta inventada?
6. ¿Qué registros necesita una auditoría?
7. ¿Cómo cambiamos de modelo sin rehacer el negocio?

## 11. Ejercicio de arquitectura

Diseña un agente para una tienda que recibe consultas sobre diez productos:
- identifica qué preguntas debe hacer;
- define las fuentes de precio e inventario;
- diseña herramientas de consulta;
- limita descuentos y promesas;
- establece cuándo deriva a una persona;
- registra el resultado;
- define cinco pruebas de error.

**Entregable:** diagrama de arquitectura, matriz de permisos, esquema de datos, casos de prueba y KPI.

## 12. Referencias técnicas

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Google Developers — Guide to AI Agent Protocols](https://developers.googleblog.com/developers-guide-to-ai-agent-protocols/)
- [Google Developers — Universal Commerce Protocol](https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/)
- [W3C — E-Commerce for Humans and AI Agents](https://www.w3.org/2026/ecommerce-agents/report.html)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OWASP — Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

[Volver al volumen 14](./14-inteligencia-artificial-automatizacion-comercial.md) · [Volver a la biblioteca avanzada](./README.md)
