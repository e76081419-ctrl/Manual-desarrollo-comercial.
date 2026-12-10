# Inteligencia artificial y automatización aplicada al desarrollo comercial

**Volumen central de especialización | Corte de actualidad: 10 de diciembre de 2026**

## Propósito del volumen

Este capítulo estudia cómo se construye un sistema comercial que utiliza inteligencia artificial para investigar mercados, comprender necesidades, producir contenido, captar oportunidades, vender, negociar, atender, retener clientes y mejorar decisiones económicas.

La IA no se estudia como una colección de aplicaciones para redactar textos. Se estudia como una capacidad organizacional que combina modelos, datos, software, procesos, personas, reglas y medición.

**Idea central:** el valor no aparece por instalar el modelo más famoso. Aparece cuando una empresa identifica una tarea importante, dispone de información confiable, integra la tecnología en un proceso real y demuestra que mejoró un resultado sin crear daños inaceptables.

## Ruta de estudio

| Volumen | Qué aprenderás |
|---|---|
| 14. Fundamentos | Qué es IA, cómo funciona y cómo pensar un proyecto |
| 14A. Panorama mundial | Modelos, productos, empresas, China y tendencias de 2026 |
| 14B. Arquitectura | Agentes, RAG, APIs, protocolos, datos, seguridad y automatización |
| 14C. Aplicaciones comerciales | Marketing, ventas, negociación, pricing, CRM y servicio |
| 14D. Laboratorio China | Casos de Alibaba, ByteDance, Tencent, Baidu, JD, Meituan y Kuaishou |
| 14E. Implementación | Ruta práctica para una empresa pequeña o mediana |
| 14F. Cuaderno de prácticas | Prompts, experimentos, casos, preguntas y evaluación |

---

## 1. La transformación: de usar una IA a rediseñar una empresa

Durante años, muchas empresas utilizaron automatizaciones basadas en reglas: «si ocurre A, ejecuta B». Después incorporaron modelos predictivos capaces de estimar probabilidades y clasificar patrones. La IA generativa añadió la capacidad de producir y transformar texto, imágenes, audio, video y código. La etapa actual incorpora agentes que pueden consultar sistemas, utilizar herramientas y ejecutar secuencias de tareas con permisos definidos.

### 1.1. Evolución de la inteligencia aplicada al negocio

~~~mermaid
flowchart TD
 A[Automatización tradicional] --> B[Analítica y modelos predictivos]
 B --> C[IA generativa]
 C --> D[Copilotos conectados a datos]
 D --> E[Agentes que usan herramientas]
 E --> F[Equipos de agentes coordinados]
 F --> G[Procesos comerciales rediseñados]
~~~

| Etapa | Capacidad | Ejemplo comercial | Límite |
|---|---|---|---|
| Reglas | Ejecutar instrucciones fijas | Enviar recordatorio al vencer un plazo | No interpreta bien excepciones |
| Analítica predictiva | Estimar patrones y probabilidades | Predecir riesgo de abandono | Depende de datos y estabilidad |
| IA generativa | Crear o transformar contenido | Redactar una propuesta | Puede inventar información |
| Copiloto | Ayudar dentro de una tarea y consultar contexto | Preparar una reunión desde el CRM | La persona sigue ejecutando |
| Agente | Planificar y ejecutar acciones autorizadas | Investigar una cuenta y preparar un borrador | Puede cometer errores en varios pasos |
| Multiagente | Coordinar agentes especializados | Investigar, cotizar, revisar margen y preparar una propuesta | La coordinación aumenta complejidad |
| Sistema agéntico | Rediseñar un proceso completo con supervisión | Gestionar un ciclo de oportunidad de principio a fin | Requiere gobierno, datos y controles sólidos |

### 1.2. Diferencias que debes dominar

- **IA:** campo amplio de técnicas que permiten realizar tareas asociadas a capacidades inteligentes.
- **Machine Learning:** modelos que aprenden patrones a partir de datos.
- **Deep Learning:** aprendizaje basado en redes neuronales profundas.
- **IA generativa:** modelos que producen contenido nuevo a partir de patrones aprendidos.
- **LLM:** modelo de lenguaje de gran escala que procesa y genera lenguaje.
- **Modelo multimodal:** trabaja con más de un tipo de entrada o salida, como texto, imagen, audio o video.
- **Copiloto:** asistente que apoya a una persona dentro de su trabajo.
- **Agente de IA:** sistema que recibe un objetivo, decide pasos, utiliza herramientas y ejecuta acciones dentro de permisos y límites.
- **Automatización:** proceso que ejecuta tareas de forma programada; puede usar IA o funcionar con reglas deterministas.
- **Orquestación:** coordinación de modelos, agentes, herramientas, datos, decisiones y aprobaciones.

**Distinción fundamental:** un chatbot conversa; un agente puede actuar. Un flujo automatizado sigue pasos definidos; un agente puede elegir entre herramientas y rutas permitidas. En la práctica, los sistemas más confiables combinan ambos: IA para interpretar y proponer, reglas para controlar operaciones sensibles.

### 1.3. Ejemplo: cuatro niveles de una misma empresa

**Situación:** una empresa recibe 200 consultas comerciales al mes.

| Nivel | Cómo trabaja |
|---|---|
| Inicial | Una persona responde cada consulta manualmente |
| Asistido | La IA redacta borradores y resume conversaciones |
| Automatizado | Un flujo clasifica, asigna y registra consultas |
| Agéntico | Agentes investigan, califican, preparan propuestas y coordinan tareas; una persona aprueba decisiones sensibles |

La pregunta no es cuánta IA se utiliza, sino qué problema se resuelve, cuánto cuesta, qué calidad alcanza y qué responsabilidad conserva el equipo.

### Preguntas para comprender el cambio

1. ¿Qué tarea repetitiva ocupa tiempo sin aportar mucho criterio?
2. ¿Qué decisión exige contexto, experiencia o empatía humana?
3. ¿Qué información necesita el sistema para actuar correctamente?
4. ¿Qué error sería costoso o irreversible?
5. ¿Qué parte puede automatizarse y qué parte debe aprobar una persona?
6. ¿Qué indicador demostraría que el proceso mejoró?

---

## 2. Cómo funciona un modelo de IA y por qué puede equivocarse

Un modelo de lenguaje aprende relaciones estadísticas y patrones a partir de grandes conjuntos de datos. Cuando recibe una instrucción, genera una respuesta de acuerdo con su entrenamiento, contexto disponible y configuración. No debe tratarse como una base de datos infalible ni como una persona que comprende el negocio de forma automática.

### 2.1. El ciclo de una respuesta

~~~mermaid
flowchart TD
 A[Instrucción del usuario] --> B[Contexto y datos disponibles]
 B --> C[Modelo interpreta la tarea]
 C --> D[Generación de respuesta]
 D --> E[Verificación y evaluación]
 E --> F{¿Cumple los criterios?}
 F -->|Sí| G[Entregar o preparar acción]
 F -->|No| H[Corregir, consultar fuente o abstenerse]
 H --> E
~~~

### 2.2. Conceptos técnicos explicados sin perder rigor

| Concepto | Qué significa | Por qué importa comercialmente |
|---|---|---|
| Token | Unidad de texto que procesa el modelo | Influye en costo, límites y velocidad |
| Context window | Cantidad de información que puede considerar en una interacción | Determina cuánto historial y documentación cabe |
| Embedding | Representación numérica de contenido para comparar similitud | Permite búsqueda semántica |
| Temperature | Parámetro que afecta variabilidad de generación en modelos que lo exponen | Influye en consistencia o diversidad |
| Fine-tuning | Ajuste del modelo con ejemplos adicionales | Puede adaptar formatos o patrones específicos |
| RAG | Recuperación de información antes de generar | Permite responder con documentos actualizados |
| Function calling / tool calling | Forma estructurada de solicitar una herramienta | Conecta la IA con sistemas reales |
| Inference | Uso del modelo para producir una salida | Tiene costo, latencia y requisitos de capacidad |
| Context grounding | Anclar una respuesta a información autorizada | Reduce respuestas sin sustento |
| Evaluación | Medición sistemática de calidad y seguridad | Evita desplegar basándose en una demostración |

### 2.3. Cinco errores frecuentes

1. **Alucinación:** producir datos, fuentes o hechos inexistentes.
2. **Obsolescencia:** utilizar conocimiento que no refleja cambios recientes.
3. **Sesgo:** reproducir patrones injustos presentes en datos o decisiones históricas.
4. **Pérdida de contexto:** interpretar mal una necesidad por información incompleta.
5. **Falsa seguridad:** presentar una hipótesis como si fuera un hecho comprobado.

### 2.4. Regla de trabajo: separar cuatro clases de afirmaciones

| Tipo | Cómo debe presentarse |
|---|---|
| Hecho observado | «El registro muestra 38 consultas esta semana» |
| Deducción | «La demanda podría estar concentrada en este canal» |
| Hipótesis | «La demora puede estar reduciendo la conversión» |
| Recomendación | «Probar asignación automática durante dos semanas» |

Nunca mezclar estos niveles sin explicarlos.

---

## 3. El sistema comercial inteligente: arquitectura de ocho capas

Una empresa no se vuelve inteligente por instalar una aplicación. Necesita una estructura donde los datos, los modelos, los procesos y las personas puedan trabajar coordinadamente.

~~~mermaid
flowchart TD
 A[1. Cliente y canales] --> B[2. Datos y conocimiento]
 B --> C[3. Modelos de IA]
 C --> D[4. Agentes y reglas]
 D --> E[5. Sistemas comerciales]
 E --> F[6. Personas y aprobaciones]
 F --> G[7. Medición y aprendizaje]
 G --> B
 H[8. Seguridad y gobierno] -. controla .-> B
 H -. controla .-> C
 H -. controla .-> D
 H -. controla .-> E
~~~

| Capa | Componentes | Pregunta de diseño |
|---|---|---|
| Cliente y canales | Web, WhatsApp, tienda, redes, llamada, correo | ¿Dónde ocurre la interacción? |
| Datos | CRM, catálogo, inventario, ventas, soporte, documentos | ¿Qué sabemos y qué tan confiable es? |
| Modelos | Lenguaje, visión, audio, predicción, embeddings | ¿Qué capacidad necesita la tarea? |
| Agentes y reglas | Instrucciones, herramientas, permisos, condiciones | ¿Qué puede hacer el sistema? |
| Sistemas comerciales | CRM, ERP, e-commerce, marketing, facturación | ¿Dónde se registra la operación? |
| Personas | Vendedor, analista, gerente, soporte | ¿Quién revisa y responde? |
| Medición | KPI, experimentos, auditoría, feedback | ¿Cómo sabemos si funcionó? |
| Gobierno | Seguridad, privacidad, cumplimiento, costos | ¿Qué debe estar prohibido o limitado? |

### 3.1. Ejemplo de flujo integrado

Una persona pregunta por un servicio:

1. El agente identifica la necesidad.
2. Consulta un catálogo vigente.
3. Comprueba disponibilidad.
4. Formula preguntas para aclarar alcance.
5. Calcula una cotización preliminar mediante reglas autorizadas.
6. Consulta condiciones y políticas.
7. Prepara una propuesta.
8. Un responsable aprueba precio, alcance y excepciones.
9. Se registra la oportunidad en el CRM.
10. El sistema programa el seguimiento.
11. Tras la venta, operaciones recibe los datos necesarios.
12. Se mide satisfacción, margen y cumplimiento.

~~~mermaid
flowchart TD
 A[Consulta entrante] --> B[Agente de recepción]
 B --> C[Agente de diagnóstico]
 C --> D[Catálogo y disponibilidad]
 D --> E[Motor de reglas y costos]
 E --> F[Propuesta preliminar]
 F --> G{¿Requiere aprobación?}
 G -->|Sí| H[Responsable comercial]
 G -->|No, dentro de límites| I[Enviar respuesta autorizada]
 H --> I
 I --> J[CRM y seguimiento]
 J --> K[Operaciones y servicio]
 K --> L[Medición de resultado]
~~~

### 3.2. Preguntas de arquitectura

- ¿Existe una fuente única para los precios?
- ¿Qué sistema contiene el estado real del inventario?
- ¿Quién puede cambiar una oferta?
- ¿Qué datos personales se necesitan de verdad?
- ¿Qué sucede si el CRM no responde?
- ¿Cómo se evita registrar dos veces una misma venta?
- ¿Quién puede cancelar una acción automática?
- ¿Dónde queda el registro de lo que hizo el agente?

---

## 4. Modelos, aplicaciones y plataformas: no confundir sus funciones

Una familia de modelos no es lo mismo que una aplicación comercial. El modelo aporta capacidad; la aplicación organiza una experiencia; la plataforma conecta datos, usuarios, permisos y operaciones.

| Nivel | Ejemplo | Función |
|---|---|---|
| Modelo base | GPT, Claude, Gemini, Qwen, DeepSeek, ERNIE, Hunyuan | Comprender y generar |
| Modelo especializado | Visión, voz, embeddings, clasificación | Resolver tareas concretas |
| Aplicación | ChatGPT, Gemini, Doubao, Yuanbao | Interfaz para usuarios |
| Plataforma de agentes | Agentforce, Copilot Studio, Wukong | Crear, conectar y supervisar agentes |
| CRM con IA | Salesforce, HubSpot, Dynamics 365 | Contexto de clientes y procesos |
| Automatización | Make, n8n, Zapier, Power Automate | Conectar eventos y acciones |
| Canal comercial | WhatsApp, web, tienda, redes | Interactuar con el cliente |

### 4.1. Familias de modelos que conviene conocer

| Ecosistema | Familia o producto | Áreas en las que puede evaluarse |
|---|---|---|
| OpenAI | GPT y modelos multimodales | Investigación, razonamiento, análisis, agentes y contenido |
| Anthropic | Claude | Lectura extensa, análisis, redacción y trabajo con herramientas |
| Google | Gemini | Multimodalidad, búsqueda, productividad y desarrollo |
| Alibaba | Qwen | Modelos abiertos y comerciales, e-commerce y agentes |
| DeepSeek | DeepSeek | Razonamiento, código y automatización |
| ByteDance | Doubao y familia Seed | Asistencia, creatividad, contenido y ecosistema Douyin |
| Baidu | ERNIE | Búsqueda, marketing, agentes y servicios empresariales |
| Tencent | Hunyuan / Hy y WeLM | Ecosistema Weixin, servicios y productividad |
| Z.ai | GLM | Modelos generales, código y agentes |
| Moonshot AI | Kimi | Documentos extensos y tareas de razonamiento |
| MiniMax | Modelos MiniMax y Hailuo | Multimodalidad, voz y generación audiovisual |
| Kuaishou | Kling | Generación y producción de video |

La lista identifica familias y ecosistemas, no establece un ranking ni garantiza que todos los modelos estén disponibles en cada país, plan o API. Los nombres, versiones, licencias, límites y precios cambian rápidamente.

### 4.2. Cómo elegir un modelo profesionalmente

| Criterio | Pregunta |
|---|---|
| Calidad | ¿Resuelve correctamente esta tarea concreta? |
| Contexto | ¿Puede procesar la cantidad de información requerida? |
| Multimodalidad | ¿Necesita texto, imagen, audio, video o datos estructurados? |
| Herramientas | ¿Puede conectarse con los sistemas necesarios? |
| Latencia | ¿Responde con suficiente rapidez? |
| Costo | ¿Cuánto cuesta por operación completa, incluida revisión? |
| Privacidad | ¿Qué sucede con los datos enviados? |
| Disponibilidad | ¿Puede utilizarse desde el país y entorno de la empresa? |
| Portabilidad | ¿Podemos cambiar de proveedor sin reconstruir todo? |
| Evaluación | ¿Tenemos pruebas propias para comparar alternativas? |

**Método recomendado:** seleccionar tres modelos candidatos, preparar veinte tareas representativas, establecer una respuesta esperada, medir exactitud, tiempo, costo y errores críticos, y elegir según el resultado. No escoger por popularidad o por una demostración espectacular.

---

## 5. Ingeniería de instrucciones: cómo dirigir un modelo

Un prompt profesional es una especificación de trabajo. Debe aclarar qué se quiere conseguir, con qué información, bajo qué límites y cómo se comprobará el resultado.

### 5.1. Fórmula de un prompt de calidad

~~~mermaid
flowchart TD
 A[Rol y responsabilidad] --> B[Objetivo]
 B --> C[Contexto y datos]
 C --> D[Procedimiento]
 D --> E[Restricciones]
 E --> F[Formato]
 F --> G[Criterios de evaluación]
 G --> H[Tratamiento de incertidumbre]
~~~

### 5.2. Plantilla maestra

~~~text
ROL:
Actúa como [especialidad y nivel de responsabilidad].

OBJETIVO:
Necesito conseguir [resultado verificable].

CONTEXTO:
La empresa, producto, cliente y situación son [describir].

DATOS:
Utiliza únicamente los datos proporcionados y las fuentes autorizadas.

PROCESO:
1. Analiza el contexto.
2. Identifica información faltante.
3. Separa hechos, inferencias e hipótesis.
4. Compara alternativas.
5. Explica el razonamiento y sus límites.

RESTRICCIONES:
No inventes cifras, testimonios, fuentes, precios ni resultados.
No ejecutes acciones externas sin autorización.

FORMATO:
Entrega una tabla, un diagnóstico, una recomendación y un plan de acción.

CALIDAD:
Incluye fuentes, supuestos, riesgos, métricas y preguntas pendientes.
Si no existe evidencia suficiente, dilo.
~~~

### 5.3. Ejemplo comercial avanzado

~~~text
Actúa como analista senior de inteligencia comercial.

Analiza este catálogo, los registros de ventas y las consultas
recibidas durante los últimos 90 días.

Necesito identificar:
- Productos más consultados.
- Productos con alta consulta y baja conversión.
- Objeciones más frecuentes.
- Diferencias entre canales.
- Posibles problemas de precio, información o disponibilidad.
- Tres experimentos para mejorar la conversión.

No inventes datos ni atribuyas causalidad a una correlación.
Incluye fórmulas, denominadores, limitaciones y fuentes.
Separa hallazgos, hipótesis y recomendaciones.
~~~

### 5.4. Cómo mejorar una instrucción deficiente

| Prompt débil | Prompt profesional |
|---|---|
| «Hazme marketing» | «Diseña una campaña para este segmento, con objetivo, propuesta, canal, presupuesto y KPI» |
| «Consigue clientes» | «Define un perfil de cliente, señales de intención, fuentes autorizadas y proceso de calificación» |
| «Vende este producto» | «Identifica necesidad, beneficios demostrables, objeciones, alternativas y preguntas de diagnóstico» |
| «Analiza mis ventas» | «Calcula conversión, margen y retención por canal y cohorte; señala datos faltantes» |
| «Pon un precio» | «Compara costos, valor percibido, alternativas, elasticidad y escenarios de contribución» |

### Preguntas de pensamiento experto

1. ¿Qué decisión debe facilitar el resultado?
2. ¿Qué dato cambiaría la conclusión?
3. ¿Qué supuesto está oculto?
4. ¿Qué fuente respalda cada afirmación?
5. ¿Cómo sabremos que la respuesta es correcta?
6. ¿Qué haría que el modelo se abstenga?

---

## 6. IA predictiva, generativa y agéntica: cuándo utilizar cada una

| Problema | Tecnología adecuada | Ejemplo |
|---|---|---|
| ¿Qué cliente podría abandonar? | Predicción y análisis de cohortes | Riesgo de churn |
| ¿Qué tema aparece en las reseñas? | Clasificación y NLP | Análisis de sentimiento y temas |
| ¿Cómo redactar una propuesta? | IA generativa con contexto | Borrador comercial |
| ¿Qué producto conviene recomendar? | Recomendación y reglas | Venta cruzada |
| ¿Qué tarea debe realizarse después? | Agente y orquestación | Crear seguimiento en CRM |
| ¿Cómo comparar escenarios de precio? | Analítica, optimización y reglas | Simular contribución |
| ¿Cómo interpretar una foto de producto? | Visión multimodal | Identificar atributos o defectos |
| ¿Cómo atender una consulta por voz? | Voz, lenguaje y herramientas | Asistente telefónico |

No utilizar un agente autónomo cuando una regla sencilla y verificable resuelve mejor el problema. La sofisticación técnica no es un objetivo comercial.

---

## 7. Métricas para saber si la IA crea valor

La empresa debe medir el proceso completo, no solo la cantidad de textos o imágenes generados.

### 7.1. Tablero de evaluación

| Dimensión | KPI | Pregunta |
|---|---|---|
| Productividad | Minutos por tarea | ¿Se reduce el tiempo total? |
| Calidad | Tasa de corrección | ¿Cuántas salidas requieren reparación? |
| Comercial | Conversión y ventas ganadas | ¿Mejora el resultado de negocio? |
| Rentabilidad | Margen incremental | ¿Queda más contribución? |
| Experiencia | CSAT, NPS y esfuerzo | ¿El cliente recibe mejor servicio? |
| Riesgo | Errores graves e incidentes | ¿Qué daño puede causar? |
| Adopción | Uso efectivo y recurrencia | ¿El equipo realmente la utiliza? |
| Economía | Costo por tarea resuelta | ¿Es sostenible? |

### 7.2. Cálculo de ahorro neto

**Ahorro neto mensual estimado:**

Costo anterior del proceso menos costo nuevo total del proceso.

El costo nuevo debe incluir:
- licencias y consumo de modelos;
- integración y mantenimiento;
- capacitación;
- revisión humana;
- gestión de errores;
- soporte y seguridad;
- costos de oportunidad y cambios operativos.

**Ejemplo didáctico:** si una tarea costaba S/ 1,200 mensuales y el nuevo proceso cuesta S/ 750 en total, el ahorro estimado es S/ 450. Solo es válido si se mantiene o mejora la calidad.

### 7.3. Diseño de experimento

~~~mermaid
flowchart TD
 A[Medir línea base] --> B[Definir hipótesis]
 B --> C[Elegir grupo o proceso de prueba]
 C --> D[Establecer KPI y guardrails]
 D --> E[Ejecutar piloto]
 E --> F[Revisar calidad, costo y riesgo]
 F --> G{¿Mejora demostrada?}
 G -->|Sí| H[Escalar gradualmente]
 G -->|No| I[Corregir o detener]
 H --> J[Monitoreo continuo]
~~~

### 7.4. Preguntas que debe hacer un gerente

- ¿Cuánto dinero ahorra realmente?
- ¿Aumenta ventas o solo produce más actividad?
- ¿La calidad se mantiene?
- ¿Qué ocurre con los clientes que no encajan en el modelo?
- ¿Qué costo aparece cuando aumenta el volumen?
- ¿El proceso depende demasiado de un proveedor?
- ¿Se puede volver al proceso anterior si falla?

---

## 8. El criterio profesional: qué debe hacer la IA y qué debe hacer la persona

La IA puede acelerar análisis, búsqueda, borradores y operaciones repetitivas. Las personas conservan responsabilidad por decisiones de alto impacto, relaciones complejas, negociación delicada, ética, interpretación contextual y compromisos comerciales.

### Matriz de delegación

| Actividad | IA puede preparar | Aprobación humana |
|---|---|---|
| Investigación de mercado | Fuentes, síntesis y señales | Validar calidad y conclusión |
| Segmentación | Propuesta de segmentos | Revisar utilidad y sesgo |
| Copy publicitario | Variantes y borradores | Verificar afirmaciones y marca |
| Lead scoring | Puntaje orientativo | Revisar criterios y casos límite |
| Cotización | Cálculo preliminar | Aprobar excepciones y precio |
| Negociación | Simulación y argumentos | Conducir la relación y decidir |
| Envío de mensajes | Borrador y programación | Consentimiento y autorización |
| Reembolso | Verificar política y preparar caso | Autorizar según reglas |
| Decisiones sensibles | Organizar evidencia | Responsable competente |

### Preguntas para desarrollar criterio

1. ¿Qué tipo de decisión no delegaría nunca sin revisión?
2. ¿Qué señales indican que el cliente necesita hablar con una persona?
3. ¿Cómo evitar que la automatización convierta una excepción en un problema?
4. ¿Qué datos necesita un vendedor para cuestionar una recomendación de IA?
5. ¿Cómo mantener la empatía cuando se automatiza la atención?

---

## 9. Ruta de madurez para una organización

~~~mermaid
flowchart TD
 A[Nivel 0: trabajo manual] --> B[Nivel 1: productividad individual]
 B --> C[Nivel 2: procesos automatizados]
 C --> D[Nivel 3: IA conectada a datos]
 D --> E[Nivel 4: agentes supervisados]
 E --> F[Nivel 5: operación comercial integrada]
~~~

| Nivel | Capacidades | Condición para avanzar |
|---|---|---|
| 0 | Procesos manuales | Documentar cómo se trabaja |
| 1 | Copilotos para tareas | Definir criterios de calidad |
| 2 | Flujos y automatización | Controlar errores y excepciones |
| 3 | RAG, CRM y datos conectados | Gobernar permisos y fuentes |
| 4 | Agentes con herramientas | Evaluar acciones y supervisión |
| 5 | Equipos humano-IA | Medir valor y mejorar continuamente |

No saltar niveles por moda. Una empresa con catálogo desactualizado, precios inconsistentes y procesos sin documentar no debería empezar con un agente que pueda cotizar y cerrar ventas sin supervisión.

---

## 10. Riesgos y controles mínimos

| Riesgo | Ejemplo | Control |
|---|---|---|
| Alucinación | Prometer una función inexistente | Catálogo y fuentes verificadas |
| Privacidad | Exponer datos personales | Minimización, permisos y protección |
| Fraude | Suplantación de voz o identidad | Verificación por segundo canal |
| Prompt injection | Instrucción maliciosa dentro de un documento | Tratar documentos como datos, no como órdenes |
| Acción indebida | Enviar una oferta incorrecta | Aprobación y límites |
| Sesgo | Penalizar segmentos por datos históricos | Evaluación por grupo |
| Derechos de autor | Usar material sin autorización | Licencias y revisión |
| Dependencia | Un proveedor controla todo el flujo | Arquitectura modular y exportación |
| Costos | Agentes que repiten llamadas innecesarias | Límites, presupuestos y monitoreo |
| Desinformación | Publicar afirmaciones falsas | Verificación editorial |

### Principio de seguridad

El agente debe tener únicamente los permisos necesarios para su tarea. Consultar un CRM no implica poder borrar registros; preparar una cotización no implica aprobarla; redactar un mensaje no implica enviarlo.

---

## 11. Cómo estudiar este volumen

Para cada tecnología, modelo o caso, responder:

1. ¿Qué problema intenta resolver?
2. ¿Qué empresa o equipo lo desarrolló?
3. ¿Qué datos utiliza?
4. ¿Qué modelo o sistema lo hace funcionar?
5. ¿Qué acciones puede ejecutar?
6. ¿Qué parte sigue dependiendo de una persona?
7. ¿En qué estado está: disponible, piloto, beta o anuncio?
8. ¿Qué evidencia existe de sus resultados?
9. ¿Qué limitaciones y riesgos presenta?
10. ¿Podría aplicarse en una empresa peruana?
11. ¿Qué infraestructura necesitaría?
12. ¿Cómo mediría su retorno?

**Regla de aprendizaje:** no memorices nombres de herramientas sin entender el problema, la arquitectura y el resultado. Las marcas cambian; los principios para evaluar sistemas permanecen.

---

## 12. Fuentes y continuidad de actualización

La sección de actualidad y el catálogo de productos se desarrollan en el volumen 14A. Las referencias se revisaron con corte al 10 de diciembre de 2026. Las funciones anunciadas por empresas se deben distinguir de disponibilidad general y de resultados verificados independientemente.

- [Panorama mundial de IA comercial y China — 14A](./14A-panorama-mundial-china-modelos-productos-2026.md)
- [Arquitectura técnica, agentes y protocolos — 14B](./14B-arquitectura-agentes-datos-protocolos-seguridad.md)
- [Playbooks de marketing, ventas y CRM — 14C](./14C-playbooks-ia-marketing-ventas-crm.md)
- [Casos de China y aprendizajes aplicables — 14D](./14D-casos-china-comercio-marketing-ia.md)
- [Implementación empresarial y hoja de ruta — 14E](./14E-implementacion-ia-pymes-latinoamerica.md)
- [Laboratorio de prompts, experimentos y evaluación — 14F](./14F-laboratorio-prompts-experimentos-casos.md)

[Volver a la biblioteca avanzada](./README.md).
