# Analítica de datos e inteligencia comercial

## 1. De los datos a las decisiones

La analítica comercial convierte registros de marketing, ventas, clientes, operaciones y finanzas en información útil para decidir. Un tablero no es valioso por mostrar muchos gráficos, sino por permitir detectar cambios, explicar diferencias y actuar.

## 2. Cuatro niveles de analítica

- Descriptiva: ¿qué ocurrió?
- Diagnóstica: ¿qué factores podrían explicarlo?
- Predictiva: ¿qué podría ocurrir?
- Prescriptiva: ¿qué acción conviene evaluar?

La analítica predictiva estima probabilidades, no certezas. La prescriptiva depende de objetivos, restricciones y consecuencias.

## 3. Calidad de datos

Antes de analizar:
1. Verificar origen y responsable.
2. Definir cada campo.
3. Revisar fechas y zona horaria.
4. Identificar duplicados.
5. Tratar faltantes.
6. Comprobar unidades y monedas.
7. Revisar consistencia entre sistemas.
8. Documentar transformaciones.

Un CRM puede tener 10,000 contactos y aun así ser poco útil si hay duplicados, datos desactualizados y estados comerciales inconsistentes.

## 4. Modelo de datos comercial

Entidades comunes:
- Cliente.
- Contacto.
- Cuenta.
- Oportunidad.
- Cotización.
- Pedido.
- Producto.
- Interacción.
- Campaña.
- Incidencia.
- Factura y cobro.

Las relaciones deben diseñarse para evitar contar varias veces una misma venta o cliente. Una oportunidad puede tener múltiples contactos; una cuenta puede realizar múltiples pedidos.

## 5. Métricas y definiciones

Cada KPI debe tener:
- Nombre.
- Propósito.
- Fórmula.
- Unidad.
- Población.
- Período.
- Fuente.
- Frecuencia.
- Responsable.
- Segmentos.
- Limitaciones.

Ejemplo: «tasa de conversión» es incompleta sin aclarar si se calcula sobre visitantes, contactos, leads calificados o propuestas.

## 6. Segmentación analítica

Se puede comparar comportamiento por:
- Canal.
- Región.
- Producto.
- Tipo de cliente.
- Antigüedad.
- Tamaño de cuenta.
- Vendedor.
- Cohorte de adquisición.

La segmentación debe tener una razón. Crear demasiados cortes puede producir conclusiones inestables o revelar datos personales.

## 7. Embudo y análisis de pérdidas

Medir el volumen y conversión por etapa. Si 100 oportunidades calificadas producen 60 reuniones, 30 propuestas y 9 ventas:
- Reunión sobre oportunidad: 60 %.
- Propuesta sobre reunión: 50 %.
- Venta sobre propuesta: 30 %.
- Venta sobre oportunidad: 9 %.

La etapa con menor tasa no necesariamente es el principal problema; debe considerarse impacto, volumen, duración y calidad.

## 8. Análisis de cohortes

Agrupar clientes por fecha o característica y observar retención, ingresos y uso en períodos equivalentes. Ayuda a detectar si un cambio de canal o producto está asociado con clientes de mejor permanencia.

## 9. Atribución comercial

Los modelos de atribución distribuyen crédito entre interacciones. El primer contacto puede haber generado descubrimiento; el último puede haber facilitado conversión. Ninguno demuestra por sí solo el efecto incremental.

Cuando se necesita medir causalidad, diseñar experimentos o utilizar métodos cuasiexperimentales.

## 10. Forecasting

Un pronóstico combina historial, estacionalidad, pipeline, capacidad y supuestos. Debe incluir error histórico y escenarios.

No confundir:
- Meta: lo que se desea alcanzar.
- Pronóstico: estimación de lo que probablemente ocurrirá.
- Compromiso: resultado asumido por un responsable bajo condiciones explícitas.

## 11. Visualización

Elegir gráfico según pregunta:
- Línea: evolución temporal.
- Barras: comparación entre categorías.
- Dispersión: relación entre variables.
- Histograma: distribución.
- Cohorte o mapa de calor: comportamiento por período y grupo.
- Tabla: detalle y trazabilidad.

No usar gráficos 3D innecesarios, ejes truncados que exageren cambios ni colores que sugieran causalidad.

## 12. Caso de análisis

Las ventas suben 18 %, pero el margen cae 7 %. Descomponer por producto, canal, segmento, descuento y costo de entrega. Puede que la mezcla haya cambiado hacia productos de menor margen o que aumenten ventas urgentes. El promedio general no revela la causa.

## 13. Referencias

- Provost, F. y Fawcett, T. *Data Science for Business*.
- Few, S. *Information Dashboard Design*.
- Farris, P. W. et al. *Marketing Metrics*.
- Davenport, T. H. y Harris, J. G. *Competing on Analytics*.
- Kohavi, R., Tang, D. y Xu, Y. *Trustworthy Online Controlled Experiments*.

[Volver a la biblioteca avanzada](./00-como-estudiar-y-usar-el-manual.md).

## 14. Modelo de datos y definiciones consistentes

Antes de construir un tablero, definir entidades, relaciones y nivel de detalle. Una tabla de pedidos puede tener varias líneas por pedido; unirla directamente con una tabla de interacciones puede duplicar ingresos si no se controla la granularidad.

Documentar clave primaria, claves de relación, fecha de evento y fecha de registro, moneda y unidad, estado válido, reglas de deduplicación y tratamiento de cancelaciones y devoluciones. Una métrica correcta sobre una unión incorrecta sigue siendo incorrecta.

## 15. Árbol de métricas y KPI accionables

Un KPI debe conectarse con una decisión. Por ejemplo, ingresos puede descomponerse en clientes activos, frecuencia y valor medio. La conversión puede descomponerse por etapa. El margen puede descomponerse por precio, mezcla y costo.

Un árbol ayuda a pasar del resultado a sus impulsores. No demuestra que cada impulsor cause el resultado; plantea una estructura que debe contrastarse.

## 16. Análisis de variaciones

Cuando una métrica cambia, investigar magnitud del cambio, período y estacionalidad, segmentos que explican la variación, cambios de mezcla, cambios en definiciones o captura, eventos externos e hipótesis alternativas.

Ejemplo: el ticket medio aumenta, pero el número de pedidos cae. Puede haber un cambio hacia pedidos grandes, aumento de precio o pérdida de clientes pequeños. El promedio por sí solo no explica la situación.

## 17. Pronóstico y evaluación

Un modelo predictivo debe evaluarse fuera de la muestra utilizada para construirlo. Comparar pronóstico con resultado real y medir error con indicadores apropiados, como MAE o RMSE para variables continuas. Revisar sesgo sistemático y desempeño por segmento.

No seleccionar un modelo únicamente por una métrica agregada. Un error pequeño en promedio puede ocultar errores importantes en períodos de alta demanda.

## 18. Tableros que facilitan decisiones

Un tablero operativo debe mostrar objetivo, resultado actual, línea base, meta, variación, tendencia, segmento, responsable, umbral de alerta y acción posible.

Evitar indicadores sin dueño o que nadie revisa. Un gráfico atractivo sin decisión asociada es decoración, no gestión.

## 19. Gobernanza y privacidad de datos

Definir quién puede consultar, modificar, exportar y eliminar información. Aplicar minimización, control de acceso, retención limitada y registro de cambios. Los datos de clientes no deben copiarse a hojas personales o herramientas no autorizadas.

## 20. Ejercicio de diagnóstico

Las ventas mensuales aumentan 12 %, pero las reclamaciones aumentan 35 %. Segmenta por producto, canal, vendedor, causa y antigüedad de cliente. Comprueba si el crecimiento se concentró en una oferta con problemas operativos. Propón una métrica de protección para que el equipo no optimice ventas sacrificando calidad.

## Atlas visual: de los datos a la decisión

### Arquitectura de analítica comercial

~~~mermaid
flowchart LR
 A[CRM, ventas, web y soporte] --> B[Integración y calidad]
 B --> C[Modelo de datos]
 C --> D[Métricas definidas]
 D --> E[Dashboard y análisis]
 E --> F[Decisión]
 F --> G[Acción y medición]
 G --> A
~~~

### Árbol de descomposición de ventas

~~~mermaid
flowchart TD
 A[Ingresos] --> B[Número de clientes]
 A --> C[Frecuencia de compra]
 A --> D[Valor promedio]
 B --> E[Adquisición]
 B --> F[Retención]
 D --> G[Precio]
 D --> H[Mezcla]
~~~

El árbol ayuda a investigar impulsores. No prueba causalidad: cada relación debe contrastarse con datos y contexto.

### Dashboard ejecutivo: ejemplo de estructura

| Bloque | Indicadores | Filtro recomendado |
|---|---|---|
| Resultado | Ingresos, margen, caja | Mes y unidad |
| Embudo | Contactos, oportunidades, cierre | Canal y segmento |
| Cliente | Retención, churn, reclamos | Cohorte |
| Operación | Tiempo, errores, entregas | Proceso |
| Pronóstico | Forecast y desviación | Escenario |
| Calidad de datos | Faltantes y duplicados | Fuente |

### Flujo de investigación de una anomalía

~~~mermaid
flowchart TD
 A[Alerta o variación] --> B[Validar definición y fuente]
 B --> C[Comparar período y segmento]
 C --> D[Separar mezcla, volumen y precio]
 D --> E[Formular explicaciones]
 E --> F[Contrastar con evidencia]
 F --> G[Comunicar hallazgo y límites]
 G --> H[Decidir y monitorear]
~~~

### Cómo piensa un analista senior

Primero pregunta si el dato es confiable, si el denominador es correcto y si cambió la definición. Luego segmenta, compara y busca explicaciones alternativas. No empieza por el gráfico más bonito; empieza por la decisión que necesita información.

**Idea de Hans Rosling, en paráfrasis:** las cifras necesitan contexto, escalas y comparaciones adecuadas; sin ellos, los datos pueden crear una impresión equivocada.

## Ejemplo de dashboard con tendencia

Datos ficticios para practicar lectura de un tablero comercial.

| KPI | Actual | Meta | Variación | Acción de revisión |
|---|---:|---:|---:|---|
| Ingresos | 82 | 90 | -8 | Descomponer precio y volumen |
| Margen | 24 % | 28 % | -4 pp | Revisar mezcla y descuentos |
| Retención | 88 % | 90 % | -2 pp | Analizar cohortes |
| Tiempo de respuesta | 5 h | 2 h | +3 h | Revisar carga y asignación |
| Reclamos | 34 | 25 | +9 | Investigar causas y severidad |

~~~mermaid
xychart-beta
 x-axis ["Ene", "Feb", "Mar", "Abr", "May"]
 y-axis "Índice de actividad" 0 --> 100
 line [48, 55, 62, 70, 76]
 line [52, 54, 59, 63, 68]
~~~

Al publicar un gráfico real, incluir leyenda que identifique cada serie, unidad, período, fuente y notas de interpretación. No comparar indicadores de escalas diferentes en un mismo eje sin normalización o explicación.
