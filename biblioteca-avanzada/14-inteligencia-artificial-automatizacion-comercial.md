# Inteligencia artificial y automatización aplicada al desarrollo comercial

## 1. Qué aporta la IA al trabajo comercial

La inteligencia artificial puede apoyar clasificación, resumen, generación de borradores, análisis de texto, búsqueda, predicción y automatización. No sustituye la comprensión del cliente, la responsabilidad profesional ni la validación de datos.

Un caso de uso debe partir de un problema concreto y medirse por calidad, tiempo, costo, riesgo y utilidad.

## 2. Casos de uso

| Área | Aplicación posible | Control necesario |
|---|---|---|
| Investigación | Resumir fuentes y extraer temas | Verificar citas y vigencia |
| Marketing | Borradores y variaciones de contenido | Revisión de marca y hechos |
| Ventas | Resumir reuniones y preparar seguimiento | Consentimiento y corrección |
| CRM | Clasificar interacciones | Validación humana |
| Servicio | Asistente para preguntas frecuentes | Escalamiento a persona |
| Analítica | Detectar patrones y anomalías | Revisar sesgos y datos |
| Operaciones | Automatizar tareas repetitivas | Registro y recuperación de errores |

## 3. Flujo de trabajo con IA generativa

1. Definir tarea y resultado.
2. Proporcionar contexto permitido y necesario.
3. Especificar formato y criterios.
4. Pedir que separe hechos, hipótesis y recomendaciones.
5. Exigir referencias cuando corresponda.
6. Revisar exactitud.
7. Probar con casos límite.
8. Aprobar antes de publicar o ejecutar.

Un modelo puede producir información falsa con apariencia convincente. Las cifras, leyes, citas y afirmaciones sobre clientes deben verificarse.

## 4. Diseño de prompts

Un prompt profesional puede contener:
- Rol funcional.
- Objetivo.
- Contexto.
- Datos de entrada.
- Restricciones.
- Método de trabajo.
- Formato de salida.
- Criterios de calidad.
- Tratamiento de incertidumbre.

**Ejemplo:**

«Analiza estos registros de oportunidades. Calcula la conversión por etapa, identifica diferencias por canal y señala datos faltantes. No inventes valores. Separa hallazgos observados, hipótesis y recomendaciones. Indica fórmula y denominador de cada métrica».

La calidad depende también de los datos y de la definición de la tarea; un prompt largo no corrige datos deficientes.

## 5. Automatización de procesos

Una automatización se diseña como:
- Disparador.
- Condiciones.
- Acción.
- Datos requeridos.
- Registro.
- Manejo de error.
- Escalamiento.
- Control de permisos.

Ejemplo: cuando una oportunidad cambia a «propuesta enviada», crear una tarea de seguimiento para el responsable. No enviar mensajes automáticos repetidos sin verificar consentimiento, estado y preferencia del contacto.

## 6. Lead scoring

El lead scoring asigna una puntuación para priorizar contactos. Puede combinar:
- Ajuste firmográfico.
- Necesidad expresada.
- Comportamiento relevante.
- Interacción reciente.
- Capacidad y compatibilidad.

Una puntuación no demuestra intención ni debe convertirse en decisión automática de exclusión. Se debe validar con resultados reales, revisar falsos positivos y negativos y evitar variables que funcionen como proxies discriminatorios.

## 7. Modelos predictivos

Los modelos pueden estimar probabilidad de conversión, churn o demanda. Para utilizarlos:
1. Definir objetivo y horizonte.
2. Construir datos históricos adecuados.
3. Separar entrenamiento y evaluación.
4. Evitar fuga de información.
5. Medir precisión, recall, calibración y costo de errores.
6. Revisar desempeño por segmentos.
7. Monitorear cambios de comportamiento.
8. Permitir revisión humana cuando el impacto sea importante.

Una alta exactitud global puede ocultar errores graves en grupos pequeños.

## 8. Arquitectura básica de automatización

~~~mermaid
flowchart LR
 A["CRM / Formularios / Ventas"] --> B["Validación y permisos"]
 B --> C["Reglas y automatizaciones"]
 C --> D["IA: clasificación o resumen"]
 D --> E["Revisión humana según riesgo"]
 E --> F["CRM / Tareas / Reportes"]
 F --> G["Monitoreo y auditoría"]
~~~

## 9. RAG y uso de conocimiento interno

Retrieval-Augmented Generation (RAG) combina búsqueda en documentos autorizados con generación de respuestas. Puede ayudar a consultar catálogos, manuales y políticas.

Para implementarlo:
- Seleccionar documentos vigentes.
- Definir permisos por usuario.
- Dividir y etiquetar contenido.
- Recuperar fragmentos pertinentes.
- Mostrar fuentes.
- Indicar cuando no existe evidencia.
- Evitar mezclar documentos de acceso diferente.
- Evaluar respuestas con preguntas reales.

RAG reduce algunos errores de conocimiento, pero no garantiza exactitud ni impide recuperar un documento incorrecto.

## 10. Riesgos y gobernanza

- Privacidad y tratamiento de datos.
- Información confidencial.
- Derechos de autor y licencias.
- Sesgos y discriminación.
- Alucinaciones.
- Seguridad y prompt injection.
- Acciones automáticas no autorizadas.
- Dependencia de proveedores.
- Retención de datos.
- Trazabilidad.

No introducir información personal o empresarial sensible en herramientas sin autorización y controles adecuados. En Perú, revisar la Ley N.º 29733 y su normativa aplicable, además de las obligaciones contractuales y sectoriales.

## 11. Evaluación de un caso de uso

Antes de desplegar, calcular:
- Tiempo actual por tarea.
- Volumen mensual.
- Costo de proceso.
- Tasa de error.
- Costo de revisión.
- Costo tecnológico.
- Riesgo de daño.
- Ahorro o mejora esperada.

La automatización no es conveniente si el costo de supervisión y riesgo supera el beneficio.

## 12. Referencias

- NIST. *AI Risk Management Framework 1.0* (2023).
- NIST. *Generative Artificial Intelligence Profile* (2024).
- OECD. *OECD AI Principles*.
- ISO/IEC 42001:2023, sistema de gestión de inteligencia artificial.
- Davenport, T. H. y Ronanki, R. (2018). Artificial Intelligence for the Real World. *Harvard Business Review*.

[Volver a la biblioteca avanzada](./00-como-estudiar-y-usar-el-manual.md).

## 13. Cómo evaluar una respuesta generada por IA

La evaluación debe considerar exactitud factual, completitud, relevancia, consistencia, citas y trazabilidad, cumplimiento de instrucciones, privacidad, tono y claridad, y comportamiento ante falta de información.

Crear un conjunto de pruebas con ejemplos reales anonimizados, casos difíciles y preguntas cuya respuesta correcta sea «no hay información suficiente». No evaluar el sistema únicamente con demostraciones seleccionadas.

## 14. Alucinaciones y verificación

Un modelo generativo produce respuestas plausibles, pero puede inventar referencias, cifras o relaciones. Para reducir el riesgo: exigir fuente para afirmaciones verificables, abrir y revisar la fuente, comprobar fecha y contexto, recalcular cifras, separar citas textuales de paráfrasis, señalar incertidumbre y abstenerse cuando falta evidencia.

Una respuesta fluida no equivale a una respuesta verdadera.

## 15. RAG: recuperación de conocimiento con fuentes

Un sistema RAG necesita una colección documental autorizada, un proceso de indexación, recuperación de fragmentos, generación y evaluación. La calidad depende de vigencia del documento, permisos, metadatos, segmentación, estrategia de búsqueda, ranking de resultados, instrucciones de respuesta y trazabilidad de fuentes.

Si un documento antiguo contradice una política actual, el sistema debe reconocer vigencia y autoridad. No basta recuperar el fragmento con mayor coincidencia textual.

## 16. Automatización y niveles de riesgo

Clasificar automatizaciones:
- bajo riesgo: organizar archivos o resumir material no sensible;
- riesgo moderado: clasificar solicitudes o sugerir respuestas;
- alto riesgo: decisiones que afectan acceso, crédito, empleo, salud, derechos o condiciones importantes.

Cuanto mayor sea el impacto, más controles se requieren: revisión humana competente, registro, explicación, posibilidad de corregir, pruebas, monitoreo y mecanismo de apelación.

## 17. Human-in-the-loop

La supervisión humana debe ser real, no un botón de aprobación automática. La persona debe contar con información, tiempo, autoridad y capacidad para rechazar la recomendación del modelo.

Definir cuándo se escala: baja confianza, datos contradictorios, cliente vulnerable, solicitud legal, incidente de seguridad o decisión de alto impacto.

## 18. Caso de uso: asistente de ventas

Un asistente puede resumir reuniones y preparar borradores de seguimiento. El flujo seguro:
1. informar y obtener permisos necesarios para grabar o procesar;
2. limitar acceso a la transcripción;
3. generar un resumen con hechos y tareas;
4. permitir corrección por el vendedor;
5. no enviar automáticamente sin aprobación;
6. registrar cambios;
7. eliminar o retener según política.

El modelo no debe inventar compromisos ni atribuir al cliente una aceptación que no expresó.

## 19. Cálculo de valor de automatización

Comparar costo actual con costo futuro: tiempo humano ahorrado, costo de tecnología, integración, capacitación, revisión, errores, soporte, seguridad y mantenimiento.

Una automatización puede reducir minutos por tarea y aumentar el volumen de errores. Evaluar calidad total, no solo velocidad.

## 20. Ejercicio de gobernanza

Una empresa quiere utilizar IA para priorizar clientes potenciales. Define variables permitidas, datos prohibidos, finalidad, evaluación de sesgo, métricas de error, revisión humana y procedimiento de reclamo. Explica por qué una puntuación no debe ser la única razón para excluir a un posible cliente.

## Atlas visual: IA aplicada con control y responsabilidad

### Arquitectura de un asistente con recuperación de conocimiento

~~~mermaid
flowchart TD
 A[Documentos autorizados] --> B[Preparación y metadatos]
 B --> C[Índice de búsqueda]
 D[Pregunta del usuario] --> E[Recuperación de fragmentos]
 C --> E
 E --> F[Modelo genera respuesta]
 F --> G[Fuentes y verificación]
 G --> H[Revisión humana según riesgo]
 H --> I[Respuesta o acción autorizada]
~~~

### Matriz de riesgo de automatización

| Riesgo | Ejemplo | Control mínimo |
|---|---|---|
| Bajo | Clasificar documentos públicos | Muestreo y corrección |
| Medio | Priorizar consultas comerciales | Validación, monitoreo y apelación |
| Alto | Decidir crédito, empleo o acceso a servicios | Evaluación especializada, supervisión efectiva y controles legales |

### Ciclo de evaluación de IA

~~~mermaid
flowchart LR
 A[Definir tarea y riesgo] --> B[Crear casos de prueba]
 B --> C[Evaluar exactitud y seguridad]
 C --> D[Revisión humana]
 D --> E[Despliegue limitado]
 E --> F[Monitoreo y auditoría]
 F --> G[Corrección o retiro]
~~~

### Dashboard de un sistema de IA

Medir tasa de respuestas verificadas, errores graves, citas correctas, abstenciones apropiadas, escalamiento humano, tiempo ahorrado, costo por tarea, incidentes de privacidad y satisfacción de usuarios.

### Cómo piensa un responsable de IA

No pregunta únicamente si el modelo responde rápido. Pregunta qué datos utiliza, qué puede revelar, cuándo inventa, quién responde por la decisión y cómo se corrige un error. La automatización debe tener límites explícitos.

**Idea de Norbert Wiener, en paráfrasis:** los sistemas automatizados deben diseñarse considerando sus efectos humanos y sociales; el control técnico no puede separarse de la responsabilidad.
