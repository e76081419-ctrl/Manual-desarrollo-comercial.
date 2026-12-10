# 14C. Playbooks de IA aplicada a marketing, ventas, negociación, precios y CRM

Este volumen convierte los conceptos técnicos en procesos comerciales que pueden diseñarse, probarse y medirse.

## 1. Inteligencia de mercado y escucha social

### Objetivo
Detectar necesidades, cambios de comportamiento, problemas, tendencias y movimientos competitivos.

### Flujo de trabajo

~~~mermaid
flowchart TD
 A[Fuentes autorizadas] --> B[Recolección]
 B --> C[Limpieza y clasificación]
 C --> D[Temas, entidades y sentimiento]
 D --> E[Segmentación y tendencias]
 E --> F[Hipótesis comerciales]
 F --> G[Validación con clientes y datos]
 G --> H[Decisión]
~~~

Fuentes posibles: reseñas públicas, comentarios, encuestas, entrevistas, búsquedas, tickets de soporte, CRM, catálogos y reportes sectoriales. Respetar términos de uso, privacidad y permisos; no recopilar datos personales innecesarios.

### Prompt de investigación

~~~text
Actúa como investigador de mercado.
Analiza los comentarios y reseñas que te proporciono.

Clasifica cada observación por:
- necesidad;
- problema;
- expectativa;
- objeción;
- alternativa mencionada;
- emoción expresada;
- segmento probable, solo si hay evidencia.

No infieras datos demográficos que no aparecen.
Agrupa temas repetidos, conserva ejemplos anonimizados,
muestra la frecuencia por tema y señala limitaciones.
Termina con preguntas para una investigación posterior.
~~~

### Preguntas de analista

- ¿Qué necesidad aparece de forma recurrente?
- ¿Qué problema se repite y en qué segmento?
- ¿Qué evidencia contradice la interpretación inicial?
- ¿Qué temas son tendencia y cuáles son casos aislados?
- ¿Qué se debe comprobar con entrevistas?

## 2. Segmentación inteligente y perfiles de clientes

La IA puede ayudar a organizar segmentos, pero la segmentación debe tener sentido comercial y no apoyarse en atributos sensibles o proxies discriminatorios.

### Variables de segmentación

| Tipo | Variables posibles |
|---|---|
| Firmográficas B2B | Industria, tamaño de empresa, ubicación comercial, modelo de negocio |
| Conductuales | Frecuencia de compra, productos consultados, uso del servicio |
| Necesidad | Problema, resultado buscado, urgencia expresada |
| Valor comercial | Margen, recurrencia, costo de atención |
| Etapa | Descubrimiento, consideración, compra, renovación |

~~~mermaid
flowchart TD
 A[Datos autorizados] --> B[Definir unidad de análisis]
 B --> C[Seleccionar variables pertinentes]
 C --> D[Crear segmentos]
 D --> E[Validar con comportamiento real]
 E --> F[Diseñar propuesta por segmento]
 F --> G[Medir respuesta y revisar]
~~~

No convertir un segmento en una etiqueta permanente. Los clientes cambian de necesidad y contexto.

## 3. GEO, SEO y contenido para asistentes de IA

El contenido debe responder preguntas reales, explicar características, demostrar experiencia y ofrecer datos consistentes.

### Sistema de contenido

~~~mermaid
flowchart TD
 A[Pregunta del cliente] --> B[Investigación]
 B --> C[Contenido útil]
 C --> D[Datos estructurados y fuentes]
 D --> E[Publicación y distribución]
 E --> F[Medición de visibilidad]
 F --> G[Preguntas no resueltas]
 G --> B
~~~

### Checklist de contenido legible por agentes

- título y descripción específicos;
- atributos técnicos claros;
- precio y disponibilidad actualizados;
- identidad del negocio;
- políticas de entrega, devolución y garantía;
- imágenes con contexto y texto alternativo;
- preguntas frecuentes reales;
- referencias y evidencia;
- datos estructurados cuando corresponda;
- consistencia entre web, catálogo y perfiles oficiales.

### Experimento GEO

Seleccionar 30 preguntas de compradores, probarlas en distintos asistentes y registrar:
- si aparece la marca;
- qué producto o servicio se recomienda;
- qué atributos se citan;
- si la fuente es correcta;
- si existe enlace;
- si el dato está actualizado;
- si el resultado genera visita o consulta.

No comprar reseñas falsas ni crear páginas repetitivas para engañar algoritmos.

## 4. Producción de campañas y creatividades

La IA multimodal puede producir borradores de anuncios, guiones, imágenes, videos, subtítulos, traducciones y variaciones. La empresa debe conservar control sobre derechos, afirmaciones, identidad de marca y calidad del producto representado.

### Flujo creativo

~~~mermaid
flowchart TD
 A[Brief y objetivo] --> B[Segmento y propuesta de valor]
 B --> C[Concepto creativo]
 C --> D[Texto, imagen, audio y video]
 D --> E[Revisión de marca y derechos]
 E --> F[Prueba de variantes]
 F --> G[Distribución]
 G --> H[Resultados y aprendizaje]
 H --> B
~~~

### Matriz de experimentación creativa

| Variable | Alternativa A | Alternativa B |
|---|---|---|
| Gancho | Problema | Resultado deseado |
| Formato | Imagen | Video corto |
| Prueba | Testimonio autorizado | Demostración |
| Oferta | Paquete básico | Paquete completo |
| CTA | Solicitar información | Reservar una llamada |

Cambiar una variable por prueba cuando sea posible. Si se modifican muchas a la vez, será difícil identificar qué produjo el resultado.

## 5. Publicidad y optimización de campañas

La IA puede analizar campañas, detectar anomalías, generar variantes, proponer presupuestos y resumir resultados. Las decisiones de inversión deben estar limitadas por presupuesto, atribución y rentabilidad.

### Ciclo de campaña

~~~mermaid
flowchart LR
 A[Objetivo y audiencia] --> B[Creatividades y oferta]
 B --> C[Prueba inicial]
 C --> D[Medición]
 D --> E[Análisis por segmento]
 E --> F[Redistribución controlada]
 F --> G[Aprendizaje]
 G --> B
~~~

### KPI esenciales

- CPM: costo por mil impresiones.
- CTR: clics respecto de impresiones.
- CPC: costo por clic.
- CPL: costo por lead.
- CAC: costo de adquisición de cliente.
- CVR: tasa de conversión.
- ROAS: ingresos atribuidos respecto del gasto publicitario.
- Margen incremental: contribución atribuible a la acción, cuando pueda estimarse.
- Tasa de cancelación y devolución: efectos adversos de la campaña.

ROAS no equivale a rentabilidad. Se debe considerar margen, descuentos, devoluciones, costos operativos y atribución.

## 6. Prospección B2B y detección de oportunidades

Los agentes pueden vigilar señales públicas de intención: nuevas sedes, contratación, expansión, licitaciones, cambios regulatorios, inversiones y lanzamientos. Deben utilizar fuentes autorizadas y evitar recolectar datos personales de forma indebida.

~~~mermaid
flowchart TD
 A[Definir cliente ideal] --> B[Señales de oportunidad]
 B --> C[Investigación de cuenta]
 C --> D[Calificación y prioridad]
 D --> E[Hipótesis de necesidad]
 E --> F[Preparación del contacto]
 F --> G[Revisión humana]
 G --> H[CRM y seguimiento]
~~~

### Ficha de oportunidad

| Campo | Pregunta |
|---|---|
| Encaje | ¿La empresa pertenece al segmento objetivo? |
| Señal | ¿Qué cambió recientemente? |
| Necesidad | ¿Qué problema podría existir? |
| Evidencia | ¿Qué fuente lo demuestra? |
| Decisores | ¿Qué roles participan en la compra? |
| Timing | ¿Qué evento sugiere oportunidad? |
| Riesgo | ¿Qué información falta? |
| Próximo paso | ¿Qué acción aporta valor? |

No presentar una hipótesis de necesidad como si el prospecto la hubiera confirmado.

## 7. Venta consultiva asistida por IA

La IA puede preparar la conversación, pero el vendedor debe escuchar, preguntar, interpretar y construir confianza.

### Secuencia de descubrimiento

~~~mermaid
flowchart TD
 A[Preparar contexto] --> B[Acordar objetivo de conversación]
 B --> C[Preguntas de situación]
 C --> D[Preguntas de problema]
 D --> E[Implicaciones]
 E --> F[Resultado deseado]
 F --> G[Confirmar criterios de compra]
 G --> H[Proponer alternativa]
 H --> I[Próximo paso acordado]
~~~

### Antes de la reunión, pedir a la IA

- resumen de la cuenta;
- cambios recientes;
- historial de interacciones autorizado;
- hipótesis de necesidades;
- preguntas de descubrimiento;
- objeciones probables;
- pruebas o casos pertinentes;
- información que todavía no está confirmada.

### Después de la reunión

- resumen fiel;
- necesidades expresadas;
- criterios de decisión;
- compromisos y responsables;
- fechas;
- dudas pendientes;
- actualización sugerida para CRM;
- borrador de seguimiento para revisión.

Nunca atribuir al cliente un compromiso que no expresó.

## 8. Negociación y desarrollo de la labia

La IA puede funcionar como entrenador de conversación, simulador de objeciones y analista de propuestas. No debe reemplazar la responsabilidad del negociador.

### 8.1. Simulador de negociación

~~~mermaid
flowchart TD
 A[Definir objetivo] --> B[Preparar BATNA y límite]
 B --> C[Identificar intereses]
 C --> D[Simular interlocutor]
 D --> E[Practicar preguntas y objeciones]
 E --> F[Evaluar claridad y escucha]
 F --> G[Repetir con dificultad mayor]
~~~

### 8.2. Prompt de role-play

~~~text
Actúa como un comprador profesional que evalúa una propuesta.
No aceptes inmediatamente.
Formula objeciones realistas sobre precio, riesgo, plazo,
calidad, experiencia y condiciones.

Después de cada respuesta mía:
1. Evalúa si escuché la objeción.
2. Señala si hice una pregunta útil.
3. Detecta argumentos débiles o promesas no demostradas.
4. Sugiere una forma más clara de responder.
5. Asigna una puntuación de 1 a 5.

No facilites la negociación: aumenta la dificultad gradualmente.
~~~

### 8.3. Rúbrica de negociación

| Competencia | Qué observar |
|---|---|
| Preparación | Objetivo, límite y alternativa |
| Escucha | Comprensión fiel del interés |
| Preguntas | Profundidad y precisión |
| Argumentación | Claridad y evidencia |
| Empatía | Reconocimiento sin manipulación |
| Creatividad | Opciones e intercambios |
| Margen | Costo real de concesiones |
| Cierre | Acuerdos y responsables claros |

### 8.4. Preguntas de un negociador experimentado

- ¿Qué necesita realmente la otra parte?
- ¿Qué está intentando proteger?
- ¿Qué variable valora más?
- ¿Qué puedo intercambiar sin destruir margen?
- ¿Qué evidencia haría justo el acuerdo?
- ¿Cuál es mi mejor alternativa si no acordamos?
- ¿Qué condición debe quedar por escrito?

## 9. Pricing: inteligencia artificial para estrategia de precios

La IA puede analizar costos, competidores, elasticidad, sensibilidad a descuentos y escenarios. No debe fijar precios de forma opaca ni utilizar datos personales sensibles para discriminar clientes.

### Flujo de pricing

~~~mermaid
flowchart TD
 A[Objetivo de negocio] --> B[Costos y capacidad]
 B --> C[Valor y alternativas]
 C --> D[Datos de demanda]
 D --> E[Escenarios de precio]
 E --> F[Revisión comercial y legal]
 F --> G[Prueba controlada]
 G --> H[Margen, volumen y retención]
 H --> I[Ajuste]
~~~

### Análisis de descuento

| Pregunta | Cálculo o evidencia |
|---|---|
| ¿Cuál es el precio neto? | Precio de lista menos descuentos |
| ¿Cuál es el costo variable? | Insumos, comisión, entrega y servicio |
| ¿Cuál es la contribución? | Precio neto menos costos variables |
| ¿Cuánto volumen adicional se necesita? | Comparación de contribución antes y después |
| ¿Qué efecto tendrá en la marca? | Percepción, referencia y comportamiento |
| ¿Qué condición protege la operación? | Plazo, alcance y elegibilidad |

### Prompt de pricing

~~~text
Analiza esta estructura de precios.
Separa costo fijo, costo variable, precio de lista, precio neto,
descuento y margen de contribución.

Construye escenarios conservador, base y favorable.
Explica qué volumen se necesita para compensar cada descuento.
No inventes elasticidades ni precios de competidores.
Indica qué datos adicionales necesitamos para decidir.
~~~

## 10. CRM inteligente y Customer Success

El CRM deja de ser solo un registro cuando se conecta con el contexto de cliente, agentes y procesos. La IA puede resumir historial, detectar señales de riesgo, recomendar próximos pasos y apoyar la continuidad.

~~~mermaid
flowchart LR
 A[Lead] --> B[Oportunidad]
 B --> C[Cliente]
 C --> D[Onboarding]
 D --> E[Uso y soporte]
 E --> F[Renovación]
 F --> G[Expansión y recomendación]
 E --> H[Señal de riesgo]
 H --> I[Plan de recuperación]
 I --> E
~~~

### Casos de uso

| Etapa | Aplicación de IA | Control |
|---|---|---|
| Lead | Clasificar y resumir | Validar calidad |
| Oportunidad | Detectar riesgo | No reemplazar criterio |
| Venta | Preparar propuesta | Aprobar condiciones |
| Onboarding | Guía personalizada | Revisar información |
| Uso | Detectar caída de actividad | Confirmar causa |
| Soporte | Resumir tickets | Escalar casos delicados |
| Renovación | Preparar revisión de valor | Conversación humana |
| Expansión | Identificar necesidad adicional | Evitar venta innecesaria |

### Métricas de salud del cliente

- activación;
- tiempo hasta primer valor;
- uso significativo;
- resultados alcanzados;
- incidencias y reincidencias;
- satisfacción;
- retención;
- churn;
- expansión;
- margen de contribución por cohorte.

## 11. Atención al cliente: de FAQ a resolución

Un buen agente de servicio debe entender la solicitud, consultar una política vigente, ejecutar solo acciones autorizadas y escalar cuando existe riesgo o incertidumbre.

~~~mermaid
flowchart TD
 A[Cliente contacta] --> B[Identificar intención]
 B --> C[Consultar contexto y política]
 C --> D{¿Puede resolver con seguridad?}
 D -->|Sí| E[Resolver y confirmar]
 D -->|No| F[Derivar con resumen]
 E --> G[Registrar resultado]
 F --> G
 G --> H[Analizar causa y calidad]
~~~

### Cuándo escalar a una persona

- reclamo complejo;
- posible fraude;
- amenaza legal;
- cliente vulnerable;
- error de facturación;
- datos contradictorios;
- solicitud fuera de política;
- baja confianza;
- cliente pide hablar con una persona.

### KPI de servicio

Resolución en primer contacto, tiempo de respuesta, tiempo de resolución, reincidencia, CSAT, escalamiento, tasa de error, costo por caso y satisfacción por canal.

## 12. Recomendación y venta cruzada responsable

La IA puede recomendar productos complementarios, pero la recomendación debe responder a una necesidad real y respetar compatibilidad, disponibilidad, presupuesto y seguridad.

### Motor de recomendación conceptual

~~~mermaid
flowchart TD
 A[Producto o necesidad] --> B[Compatibilidad]
 B --> C[Preferencias y contexto autorizado]
 C --> D[Disponibilidad y precio]
 D --> E[Alternativas comparables]
 E --> F[Explicación de recomendación]
 F --> G[Elección del cliente]
~~~

No recomendar un producto solo porque genera más comisión. Explicar por qué es adecuado y mostrar alternativas pertinentes.

## 13. Automatización de contenidos y comercio social

Los sistemas generativos pueden ayudar a producir guiones, subtítulos, fichas, demostraciones, traducciones, avatares y adaptaciones para distintos canales.

### Proceso de contenido a venta

~~~mermaid
flowchart TD
 A[Investigación de audiencia] --> B[Propuesta y guion]
 B --> C[Producción audiovisual]
 C --> D[Revisión de derechos y producto]
 D --> E[Publicación]
 E --> F[Interacción y consultas]
 F --> G[Agente de diagnóstico]
 G --> H[Venta o reserva]
 H --> I[Postventa]
~~~

### Checklist de contenido comercial

- el producto mostrado corresponde al producto real;
- las características son correctas;
- los testimonios tienen autorización;
- las imágenes y música tienen derechos;
- se identifica contenido sintético cuando sea necesario;
- los precios y promociones son vigentes;
- las condiciones no se ocultan;
- el CTA es claro;
- se mide venta y margen, no solo visualizaciones.

## 14. Caso integrador: una agencia que ofrece servicios a empresas pequeñas

**Situación ficticia:** una agencia vende gestión de redes, campañas, páginas de aterrizaje y automatización básica.

### Sistema de trabajo asistido por IA

~~~mermaid
flowchart TD
 A[Prospección e investigación] --> B[Diagnóstico del negocio]
 B --> C[Propuesta y alcance]
 C --> D[Precio y aprobación]
 D --> E[Contrato y onboarding]
 E --> F[Producción de contenidos]
 F --> G[Campañas y automatización]
 G --> H[Dashboard de resultados]
 H --> I[Reunión de optimización]
 I --> J[Renovación y expansión]
~~~

### Qué automatizar primero

1. Formulario de diagnóstico.
2. Resumen de reunión.
3. Generación de propuesta preliminar.
4. Calendario editorial.
5. Control de aprobaciones.
6. Reporte mensual.
7. Recordatorios de seguimiento.

### Qué no delegar sin revisión

- promesas de resultados;
- presupuestos de publicidad;
- cambios de precio;
- compromisos contractuales;
- respuestas a crisis;
- decisiones sobre reembolsos;
- publicación de afirmaciones no verificadas.

## 15. Proyecto de aplicación

Escoge una empresa real o un caso ficticio y diseña:
- mapa de cliente;
- proceso actual;
- problema prioritario;
- agente o automatización;
- fuentes de datos;
- prompt o instrucciones;
- permisos;
- KPI y guardrails;
- piloto;
- análisis económico;
- plan de mejora.

**Pregunta final:** ¿la IA está ayudando a que el cliente consiga un mejor resultado o solo está haciendo que la empresa produzca más mensajes y tareas?

[Volver al volumen 14](./14-inteligencia-artificial-automatizacion-comercial.md) · [Volver a la biblioteca avanzada](./README.md)
