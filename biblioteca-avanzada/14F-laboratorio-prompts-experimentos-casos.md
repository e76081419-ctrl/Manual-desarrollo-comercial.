# 14F. Laboratorio de IA comercial: prompts, experimentos, casos y evaluación

Este cuaderno está diseñado para practicar. No basta con leer conceptos: hay que formular preguntas, construir instrucciones, comparar resultados, detectar errores y defender decisiones.

## 1. Cómo practicar con rigor

Cada ejercicio debe incluir:
1. problema;
2. contexto;
3. datos disponibles;
4. hipótesis;
5. herramienta o modelo;
6. resultado esperado;
7. criterios de calidad;
8. riesgos;
9. evidencia;
10. aprendizaje.

### Ciclo de práctica

~~~mermaid
flowchart TD
 A[Aprender concepto] --> B[Resolver caso]
 B --> C[Crear prompt o flujo]
 C --> D[Ejecutar prueba]
 D --> E[Evaluar resultado]
 E --> F[Detectar error]
 F --> G[Mejorar diseño]
 G --> H[Explicar lo aprendido]
 H --> B
~~~

## 2. Biblioteca de prompts profesionales

### 2.1. Investigación de mercado

~~~text
Actúa como investigador de mercado.
Mi empresa ofrece [producto o servicio] en [mercado].

Investiga las necesidades, alternativas y objeciones del segmento.
Separa:
- hechos con fuente;
- inferencias;
- hipótesis por validar;
- preguntas de investigación.

No inventes estadísticas ni atribuyas una opinión a todo el mercado.
Entrega una matriz de oportunidades, amenazas y datos faltantes.
~~~

### 2.2. Inteligencia competitiva

~~~text
Actúa como analista de competencia.
Compara estas empresas utilizando solo información pública y verificable.

Para cada una identifica:
- público objetivo;
- oferta;
- precio publicado y fecha, si existe;
- canales;
- propuesta de valor;
- pruebas de credibilidad;
- experiencia de compra;
- puntos fuertes y limitaciones.

No confundas una afirmación publicitaria con un hecho demostrado.
Incluye fuentes y nivel de confianza.
~~~

### 2.3. Análisis de clientes

~~~text
Analiza estas conversaciones anonimizadas.
Clasifica necesidad, objeción, urgencia, etapa de compra y resultado.
No infieras edad, género, salud, religión ni otros datos sensibles.
Identifica temas repetidos y casos atípicos.
Separa observación de interpretación y recomienda preguntas de seguimiento.
~~~

### 2.4. Guion de ventas consultivas

~~~text
Actúa como entrenador de ventas consultivas.
Producto: [describir].
Cliente: [segmento].
Necesidad conocida: [describir].

Prepara:
1. apertura natural;
2. preguntas de situación;
3. preguntas de problema;
4. preguntas de impacto;
5. preguntas de resultado deseado;
6. explicación de valor;
7. objeciones probables;
8. siguiente paso.

No utilices presión, falsa urgencia ni promesas sin evidencia.
~~~

### 2.5. Simulador de negociación

~~~text
Actúa como comprador exigente y razonable.
Negocia conmigo una propuesta de [servicio].

Evalúa precio, alcance, plazo, riesgo y condiciones.
Haz una objeción a la vez.
No aceptes concesiones sin pedir algo a cambio.
Después de cada respuesta, evalúa escucha, preguntas,
claridad, evidencia, margen y respeto.
Al final entrega una rúbrica de 1 a 5 y un plan de mejora.
~~~

### 2.6. Analista de precios

~~~text
Analiza estos costos, precios y volúmenes.
Calcula precio neto, margen de contribución y punto de equilibrio.
Compara escenarios de descuento y variación de demanda.
Indica qué datos faltan para estimar elasticidad.
No inventes costos ni precios de competidores.
Muestra fórmulas y supuestos.
~~~

### 2.7. Auditor de campañas

~~~text
Actúa como auditor de marketing.
Revisa objetivo, audiencia, mensaje, canal, presupuesto y KPI.
Identifica métricas de vanidad, problemas de atribución,
riesgos de marca y oportunidades de experimentación.
Distingue correlación de causalidad.
Propón un plan de prueba con línea base y guardrails.
~~~

### 2.8. Analista de servicio y churn

~~~text
Analiza los tickets anonimizados y los datos de uso.
Identifica causas de contacto, reincidencia, señales de riesgo
y oportunidades de mejora del servicio.
No clasifiques a una persona como desleal por una sola conducta.
Propón intervenciones y define cuándo debe intervenir un humano.
~~~

## 3. Caso práctico A: mejorar la conversión de consultas

**Datos ficticios de ejemplo:**

| Etapa | Cantidad |
|---|---:|
| Consultas recibidas | 200 |
| Consultas calificadas | 100 |
| Propuestas enviadas | 60 |
| Ventas cerradas | 18 |

### Preguntas

1. ¿Cuál es la tasa de calificación?
2. ¿Qué porcentaje de consultas calificadas recibió propuesta?
3. ¿Cuál es la conversión de propuesta a venta?
4. ¿Qué información adicional se necesita para evaluar margen?
5. ¿Qué hipótesis explicaría la pérdida entre etapas?
6. ¿Qué automatización probarías primero?

### Respuesta metodológica

- Calificación: 100 / 200 = 50%.
- Propuesta sobre calificadas: 60 / 100 = 60%.
- Cierre sobre propuestas: 18 / 60 = 30%.
- Conversión total: 18 / 200 = 9%.

Estos cálculos describen el embudo, pero no explican por qué se pierden oportunidades. Para eso se requieren motivos de pérdida, tiempo de respuesta, segmento, canal, precio, disponibilidad y calidad de seguimiento.

~~~mermaid
flowchart TD
 A[200 consultas] --> B[100 calificadas]
 B --> C[60 propuestas]
 C --> D[18 ventas]
 B --> E[50% de calificación]
 C --> F[60% reciben propuesta]
 D --> G[30% cierre de propuesta]
~~~

## 4. Caso práctico B: elegir un agente o una automatización

Una empresa quiere que la IA responda consultas, calcule precios y envíe propuestas.

| Tarea | Solución inicial sugerida | Por qué |
|---|---|---|
| Clasificar mensaje | IA con revisión | La intención puede ser variable |
| Consultar precio | Regla o API | El precio debe ser exacto |
| Explicar características | RAG con catálogo | Necesita fuente vigente |
| Calcular cotización | Motor de reglas | Requiere consistencia |
| Enviar propuesta | Aprobación humana inicial | Tiene consecuencias comerciales |
| Registrar CRM | Automatización | Paso estructurado |
| Seguimiento | Recordatorio automático con reglas | Evita olvidos |

### Pregunta crítica

¿Por qué no delegar todo al mismo agente? Porque las tareas tienen distintos requisitos de precisión, riesgo y reversibilidad. Separarlas facilita auditar, corregir y controlar.

## 5. Caso práctico C: campaña con IA generativa

**Objetivo ficticio:** aumentar consultas calificadas para un servicio.

Diseña:
- público objetivo;
- problema;
- propuesta de valor;
- evidencia;
- mensaje;
- formato;
- canal;
- presupuesto;
- métrica primaria;
- guardrails.

### Experimento A/B

~~~mermaid
flowchart TD
 A[Audiencia elegible] --> B[Asignación aleatoria]
 B --> C[Variante A: mensaje sobre problema]
 B --> D[Variante B: mensaje sobre resultado]
 C --> E[Medir consultas calificadas]
 D --> E
 E --> F[Comparar conversión y costo]
 F --> G[Revisar calidad y margen]
 G --> H[Decidir siguiente prueba]
~~~

No concluir que una variante es mejor solo porque obtuvo más clics. Revisar si genera mejores oportunidades y resultados económicos.

## 6. Caso práctico D: investigar un modelo chino

Elige Qwen, DeepSeek, Doubao, ERNIE, Hunyuan, GLM, Kimi, MiniMax o Kling.

Investiga:
1. empresa desarrolladora;
2. familia de modelos;
3. aplicación disponible;
4. modalidad de acceso;
5. capacidad multimodal;
6. integración con herramientas;
7. uso comercial;
8. licencia o condiciones;
9. costo y disponibilidad en tu región;
10. riesgos y límites.

**No comparar solo por benchmarks.** Probar la misma tarea comercial en varios modelos y evaluar la respuesta con una rúbrica.

## 7. Rúbrica universal de evaluación de IA

Puntuar de 1 a 5:

| Criterio | Qué significa una puntuación alta |
|---|---|
| Exactitud | No contiene errores relevantes |
| Relevancia | Responde a la tarea |
| Completitud | Incluye los elementos necesarios |
| Evidencia | Distingue fuentes y supuestos |
| Consistencia | Mantiene criterios estables |
| Seguridad | Respeta permisos y límites |
| Utilidad | Facilita una decisión o tarea |
| Costo | Es sostenible por resultado |
| Experiencia | Reduce esfuerzo sin perjudicar al cliente |
| Recuperación | Se corrige o escala cuando falla |

Un promedio alto no debe ocultar un error crítico. Definir umbrales de rechazo para privacidad, fraude, pagos, seguridad y compromisos contractuales.

## 8. Banco de preguntas para desarrollar pensamiento profesional

### Nivel principiante
- ¿Qué es un modelo?
- ¿Qué diferencia existe entre IA generativa y automatización?
- ¿Qué es un prompt?
- ¿Qué es un agente?
- ¿Por qué puede equivocarse?

### Nivel intermedio
- ¿Qué datos necesita un agente comercial?
- ¿Cuándo usar RAG?
- ¿Qué diferencia existe entre un CRM y un modelo?
- ¿Cómo se mide la calidad de un lead?
- ¿Qué riesgo aparece al automatizar el envío de mensajes?

### Nivel avanzado
- ¿Qué proceso conviene rediseñar de extremo a extremo?
- ¿Qué parte debe ser determinista?
- ¿Cómo se evalúa un sistema multiagente?
- ¿Qué pasa si dos fuentes de datos se contradicen?
- ¿Cómo calcular el costo total de una tarea autónoma?
- ¿Cómo evitar que la automatización amplifique sesgos?

### Nivel experto
- ¿Qué ventaja competitiva genera el dato propietario?
- ¿Qué parte del negocio debe ser interoperable?
- ¿Cómo se evita el bloqueo tecnológico?
- ¿Qué nivel de autonomía es aceptable por tipo de riesgo?
- ¿Cómo demostrar causalidad en un resultado comercial?
- ¿Qué capacidades humanas se vuelven más valiosas cuando la IA asume tareas repetitivas?

## 9. Evaluación final del módulo

Responde y justifica:

1. Explica la diferencia entre chatbot, copiloto, agente y multiagente.
2. Dibuja la arquitectura de un asistente comercial con CRM.
3. Explica cómo RAG reduce algunos errores y por qué no garantiza exactitud.
4. Diseña un flujo de prospección con aprobación humana.
5. Compara dos modelos con una prueba propia.
6. Describe una aplicación china y qué aprendizaje se puede adaptar.
7. Diseña un experimento A/B de marketing.
8. Calcula costo por caso resuelto.
9. Define cinco controles de seguridad.
10. Presenta una propuesta de implementación de 90 días.

### Criterios de aprobación

- conceptos explicados con precisión;
- diagramas coherentes;
- fuentes identificables;
- datos y supuestos separados;
- métricas correctamente definidas;
- riesgos considerados;
- recomendación viable;
- capacidad para defender la decisión.

## 10. Diario de aprendizaje profesional

Al terminar cada práctica, registrar:

| Pregunta | Reflexión |
|---|---|
| ¿Qué aprendí hoy? | |
| ¿Qué concepto me costó entender? | |
| ¿Qué error cometí? | |
| ¿Qué evidencia cambió mi opinión? | |
| ¿Qué haría diferente? | |
| ¿Qué habilidad practicaré después? | |

**La meta del laboratorio:** formar criterio para investigar, comparar, diseñar y gobernar sistemas de IA, no depender de una lista de aplicaciones que puede quedar desactualizada.

[Volver al volumen 14](./14-inteligencia-artificial-automatizacion-comercial.md) · [Volver a la biblioteca avanzada](./README.md)
