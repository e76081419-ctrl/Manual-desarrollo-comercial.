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