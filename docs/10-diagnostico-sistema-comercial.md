# Capítulo 10. Diagnóstico y diseño de un sistema comercial

## Objetivos de aprendizaje

- Diagnosticar una empresa sin asumir que necesita más publicidad.
- Diferenciar síntomas, causas e hipótesis.
- Analizar mercado, ventas, finanzas, operaciones y clientes.
- Identificar restricciones del sistema.
- Diseñar un proceso comercial medible y mejorable.

## 10.1. Diagnóstico empresarial

El diagnóstico es un proceso estructurado para comprender la situación actual, identificar problemas y oportunidades y determinar qué decisiones requieren evidencia adicional.

No consiste en elaborar una lista de recomendaciones genéricas. Debe conectar hallazgos con causas probables, prioridades y acciones medibles.

## 10.2. Cinco dimensiones de análisis

**Mercado:** demanda, competencia, tendencias, segmentos y sustitutos.

**Comercial:** generación de oportunidades, respuesta, calificación, propuestas, cierre y seguimiento.

**Financiera:** ingresos, margen, costos de adquisición, caja y rentabilidad por segmento.

**Operativa:** capacidad, inventario, personal, procesos, calidad y tiempos.

**Relacional:** satisfacción, adopción, reclamaciones, retención y referencias.

## 10.3. Síntoma, causa e hipótesis

Un síntoma es un resultado observado. Una causa es un factor que contribuye a producirlo. Una hipótesis es una explicación provisional que debe comprobarse.

Ejemplo:
- Síntoma: disminuyeron las ventas.
- Hipótesis A: llegan menos prospectos.
- Hipótesis B: disminuyó la conversión.
- Hipótesis C: cambió el precio relativo.
- Hipótesis D: hay retrasos de entrega.
- Hipótesis E: el mercado atraviesa una caída estacional.

No se debe elegir una explicación por intuición. Se comparan datos por período, segmento, canal y etapa.

## 10.4. Árbol de diagnóstico comercial

~~~mermaid
flowchart TD
    A["Disminución de ingresos"] --> B{"¿Cayeron las oportunidades?"}
    B -->|Sí| C["Revisar mercado, canales y generación de demanda"]
    B -->|No| D{"¿Cayó la conversión?"}
    D -->|Sí| E["Revisar calificación, propuesta, precio y proceso de venta"]
    D -->|No| F{"¿Cayó el ingreso por cliente?"}
    F -->|Sí| G["Revisar ticket, descuentos, mezcla y frecuencia"]
    F -->|No| H["Revisar reconocimiento, cobros y datos"]
    C --> I["Validar hipótesis con evidencia"]
    E --> I
    G --> I
    H --> I
~~~

El árbol organiza la investigación, pero no reemplaza el análisis contable ni la revisión de calidad de datos.

## 10.5. Auditoría del proceso comercial

Revisar:
1. Cómo se identifica el mercado objetivo.
2. Cómo se generan contactos.
3. Qué criterios califican oportunidades.
4. Cómo se realiza el primer contacto.
5. Qué preguntas se utilizan.
6. Cómo se construye una propuesta.
7. Cómo se negocia.
8. Cómo se registra el resultado.
9. Cómo se transfiere el cliente a operaciones.
10. Cómo se mide la continuidad.

## 10.6. Diseño del sistema comercial

Un sistema comercial debe definir segmento objetivo, propuesta de valor, canales, roles y responsabilidades, etapas del pipeline, criterios de avance, información obligatoria en CRM, frecuencia de seguimiento, métricas y reglas de privacidad y calidad.

~~~mermaid
flowchart LR
    A["Mercado objetivo"] --> B["Generación de oportunidades"]
    B --> C["Prospección"]
    C --> D["Calificación"]
    D --> E["Diagnóstico"]
    E --> F["Propuesta y negociación"]
    F --> G["Cierre"]
    G --> H["Entrega y onboarding"]
    H --> I["Retención y expansión"]
    I --> J["Datos y aprendizaje"]
    J --> A
~~~

## 10.7. Priorización de problemas

Para cada problema evaluar:
- Impacto económico.
- Frecuencia.
- Urgencia.
- Evidencia disponible.
- Esfuerzo de solución.
- Riesgo de implementación.
- Dependencias.
- Reversibilidad.

No se recomienda priorizar únicamente por facilidad. Un problema fácil de corregir puede tener impacto bajo, mientras una restricción importante puede requerir inversión y coordinación.

## 10.8. Plan de mejora

Cada iniciativa debe especificar:
- Problema observado.
- Evidencia.
- Hipótesis de causa.
- Acción propuesta.
- Responsable.
- Recursos.
- Plazo.
- Indicador.
- Línea base.
- Resultado esperado.
- Criterio para continuar o detener.

## 10.9. Caso integral: empresa de mantenimiento

La empresa tiene 70 consultas al mes, 14 contratos nuevos y 20 % de clientes que no vuelven a contratar.

Antes de recomendar publicidad, se debe investigar:
- Calidad de las consultas.
- Conversión por tipo de servicio.
- Tiempo de respuesta.
- Margen por contrato.
- Cumplimiento de plazos.
- Motivos de no recompra.
- Capacidad técnica.
- Reclamaciones.

Una posible conclusión podría ser que la captación es suficiente, pero la falta de seguimiento preventivo reduce la recompra. Otra podría ser que el margen de determinados servicios no permite ofrecer descuentos. Ambas requieren evidencia.

## 10.10. Errores de diagnóstico

- Confundir el pedido del gerente con la causa del problema.
- Recomendar campañas sin revisar capacidad.
- Usar promedios que ocultan diferencias entre segmentos.
- No entrevistar a clientes perdidos.
- No revisar costos de servir.
- Proponer demasiadas iniciativas simultáneas.
- No definir cómo se medirá el resultado.

## 10.11. Preguntas de reflexión

1. ¿Qué información se necesita antes de afirmar que una empresa necesita más clientes?
2. ¿Cómo se distingue una caída de demanda de una caída de conversión?
3. ¿Qué ocurre si el cuello de botella está en operaciones?
4. ¿Cómo evitar que una métrica incentive comportamientos perjudiciales?
5. ¿Qué condiciones justifican detener una iniciativa?

**Siguiente capítulo:** [Aplicación comparada por industrias](./11-aplicaciones-sectoriales.md).