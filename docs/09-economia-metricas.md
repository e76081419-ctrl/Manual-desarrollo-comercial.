# Capítulo 9. Economía comercial e indicadores

## Objetivos de aprendizaje

- Diferenciar ingresos, margen, beneficio y flujo de caja.
- Calcular CAC, LTV, conversión y recuperación de adquisición.
- Interpretar retención y churn.
- Comprender pipeline y cohortes.
- Evitar conclusiones basadas en métricas incompletas.

## 9.1. Por qué medir

Las métricas permiten describir resultados, detectar cambios y evaluar decisiones. Sin definiciones consistentes, una empresa puede comparar cifras que no representan lo mismo.

Cada indicador debe especificar fórmula, unidad, período, población, fuente, responsable y limitaciones.

## 9.2. Ingresos, costos y beneficio

**Ingresos:** valor reconocido por ventas o servicios según el criterio contable aplicable.

**Costos variables:** cambian con el volumen o la prestación.

**Margen de contribución:** ingresos menos costos variables atribuibles.

**Costos fijos:** no cambian directamente con el volumen dentro de un rango y período relevantes.

**Beneficio:** resultado después de reconocer los costos y gastos correspondientes.

Facturar más no garantiza obtener más beneficio. Una venta puede tener margen bajo, requerir mucho soporte o generar costos de entrega superiores a lo previsto.

## 9.3. Costo de adquisición de clientes (CAC)

Fórmula básica:

**CAC = Gastos atribuibles a adquisición / Número de clientes nuevos adquiridos**

Ejemplo ilustrativo:
- Marketing y ventas atribuibles: S/ 4,000.
- Clientes nuevos: 40.
- CAC: S/ 100.

El cálculo debe aclarar qué incluye: publicidad, salarios, comisiones, herramientas, agencias y otros costos. Para comparar períodos, se debe mantener una metodología consistente.

## 9.4. Valor de vida del cliente (LTV)

LTV estima el valor económico que una relación con el cliente puede generar durante su duración.

Aproximación para una suscripción estable:

**LTV = Ingreso mensual promedio × Margen bruto × Permanencia promedio en meses**

Ejemplo:
- Ingreso mensual: S/ 200.
- Margen bruto: 70 %.
- Permanencia: 12 meses.
- LTV estimado: S/ 1,680.

Este cálculo es simplificado. Puede ser inadecuado si los ingresos varían, hay expansión, descuentos, costos de soporte distintos o supervivencia irregular. No equivale a utilidad neta ni a valor descontado.

## 9.5. Relación LTV/CAC

**LTV/CAC = LTV estimado / CAC**

Si LTV es S/ 1,680 y CAC S/ 100, la relación es 16.8.

No se debe interpretar automáticamente como una excelente economía. Hay que comprobar calidad del LTV, costos omitidos, tiempo de recuperación, segmentación, retención, flujo de caja y capacidad de escalar.

## 9.6. Período de recuperación del CAC

**Payback = CAC / Margen bruto mensual atribuible al cliente**

Si CAC es S/ 300 y el margen bruto mensual es S/ 100, el período aproximado es de tres meses.

El cálculo supone que el margen se mantiene y que no hay cambios relevantes en cobros o costos.

## 9.7. Conversión

**Tasa de conversión = Acciones completadas / Oportunidades elegibles × 100**

Ejemplo: 12 ventas sobre 60 oportunidades calificadas = 20 %.

El denominador debe nombrarse. Conversión de visitantes a contactos no es lo mismo que conversión de propuestas a ventas.

## 9.8. Retención y churn

**Retención de clientes:**

(Clientes finales - Clientes nuevos) / Clientes iniciales × 100

**Churn:**

Clientes perdidos / Clientes iniciales × 100

Las dos fórmulas son complementarias bajo supuestos de población consistentes. En negocios con reactivaciones, fusiones de cuentas o contratos distintos se necesita una definición más precisa.

## 9.9. Ticket promedio y frecuencia

**Ticket promedio = Ingresos de ventas / Número de transacciones**

La frecuencia mide cuántas compras realiza un cliente durante un período.

Estas variables ayudan a comprender ingresos, pero deben relacionarse con margen y costos de servicio.

## 9.10. Pipeline y cobertura

El pipeline es el conjunto de oportunidades abiertas. Puede calcularse su valor nominal y, con cautela, un valor ponderado por probabilidades históricas.

Una oportunidad no es ingreso confirmado. Las probabilidades deben calibrarse con datos reales por etapa, segmento y tipo de venta.

## 9.11. Análisis de cohortes

Una cohorte agrupa clientes que comparten una característica, por ejemplo, el mes de inicio o el canal de adquisición.

Comparar cohortes permite saber si los clientes adquiridos recientemente permanecen más tiempo o utilizan mejor el producto que los de períodos anteriores.

~~~mermaid
flowchart TD
    A["Clientes adquiridos en un período"] --> B["Mes 0: incorporación"]
    B --> C["Mes 1: actividad"]
    C --> D["Mes 2: permanencia"]
    D --> E["Mes 3: renovación o abandono"]
    E --> F["Comparar cohortes y buscar causas"]
~~~

## 9.12. RFM

RFM clasifica compradores por:
- Recency: tiempo desde la última compra.
- Frequency: frecuencia de compra.
- Monetary: valor monetario acumulado.

Puede ayudar a priorizar comunicación y análisis de clientes. No debe usarse como explicación automática de motivaciones ni como sustituto de una política de privacidad.

## 9.13. Tablero de gestión

| Dimensión | Indicador | Pregunta |
|---|---|---|
| Adquisición | CAC | ¿Cuánto cuesta conseguir un cliente? |
| Conversión | Win rate | ¿Qué proporción de oportunidades se gana? |
| Velocidad | Ciclo de venta | ¿Cuánto tarda una decisión? |
| Valor | Ticket y margen | ¿Qué aporta cada operación? |
| Retención | Churn | ¿Cuántos clientes abandonan? |
| Expansión | Ingreso por cuenta | ¿Cómo evoluciona la relación? |
| Operación | Tiempo de entrega | ¿Podemos cumplir lo vendido? |

## 9.14. Errores frecuentes

- Calcular CAC solo con publicidad cuando se omite el trabajo comercial.
- Usar ingresos como si fueran margen.
- Estimar LTV con permanencia no observada.
- Comparar tasas con denominadores distintos.
- Ignorar devoluciones, descuentos y morosidad.
- Considerar pipeline como facturación.
- Atribuir causalidad a una campaña sin diseño de medición.

## 9.15. Ejercicio numérico

Una empresa invierte S/ 6,000 en adquisición y consigue 30 clientes. Cada cliente paga S/ 180 mensuales y el margen bruto es 65 %. La permanencia observada de una cohorte comparable es de 8 meses.

Calcule CAC, margen bruto mensual por cliente, LTV simplificado y payback. Luego explique qué costos o riesgos no aparecen en esos cálculos.

**Siguiente capítulo:** [Diagnóstico y diseño de un sistema comercial](./10-diagnostico-sistema-comercial.md).

## Ampliación: interpretar indicadores y tomar decisiones económicas

### 9.16. Margen bruto y margen de contribución

El margen bruto suele relacionar ingresos con costo de ventas o prestación según la clasificación contable. El margen de contribución descuenta costos variables relevantes para analizar cuánto queda para cubrir costos fijos y generar resultado.

No deben confundirse. La clasificación de costos depende del análisis y de la presentación contable. Para decisiones comerciales, documentar qué costos se incluyen.

### 9.17. Punto de equilibrio

\[
Unidades\ de\ equilibrio = \frac{Costos\ fijos}{Precio\ neto\ unitario - Costo\ variable\ unitario}
\]

Ejemplo: costos fijos de S/ 9,000, precio neto de S/ 150 y costo variable de S/ 90. La contribución unitaria es S/ 60 y el punto de equilibrio es 150 unidades.

El cálculo supone precio y costo variables constantes, una oferta homogénea y capacidad suficiente. Con varios productos se requiere una mezcla ponderada; si cambia la mezcla, cambia el punto de equilibrio.

### 9.18. Economía de adquisición

CAC debe incluir los costos de adquisición que correspondan al período y al modelo: publicidad, herramientas, personal comercial, comisiones, eventos y otros recursos atribuibles. El criterio de inclusión debe mantenerse constante y explicarse.

Separar CAC por canal, segmento y cohorte. Un promedio global puede ocultar canales con clientes muy distintos.

### 9.19. LTV: margen, tiempo y riesgo

LTV debe basarse preferentemente en margen bruto o contribución esperada, no solo en ingresos. También debe considerar permanencia, expansión, descuentos, costos de servicio y valor temporal del dinero cuando corresponda.

Una estimación basada en pocos meses de datos debe presentarse como preliminar. No utilizar una permanencia hipotética optimista para justificar cualquier CAC.

### 9.20. Métricas de embudo y denominadores

Cada tasa debe definir numerador, denominador, población y período. Por ejemplo, conversión de propuesta a venta puede calcularse con propuestas decididas durante una cohorte o con propuestas emitidas en un período; ambas definiciones responden preguntas distintas.

No mezclar oportunidades nuevas con oportunidades antiguas sin considerar el tiempo del ciclo comercial.

### 9.21. Métricas de calidad y guardrails

Acompañar ventas con reclamaciones, devoluciones, cancelaciones, margen, tiempo de entrega y morosidad. Una métrica sin protección puede incentivar resultados perjudiciales: premiar solo volumen puede aumentar descuentos y ventas inadecuadas.

### 9.22. Tablero de dirección comercial

Un tablero útil incluye:
- ingresos y margen;
- clientes nuevos y retenidos;
- CAC y payback;
- conversión por etapa;
- duración del ciclo;
- motivos de pérdida;
- satisfacción e incidencias;
- capacidad y cumplimiento;
- pronóstico y desviación.

Cada indicador necesita definición, responsable, frecuencia y decisión asociada. No llenar el tablero de métricas que nadie utiliza.

### 9.23. Ejercicio de análisis

Una empresa aumenta ingresos 20 %, pero el margen cae 8 %, las cuentas por cobrar suben 25 % y las reclamaciones se duplican. Propón un análisis por precio, mezcla, descuentos, plazos de cobro, capacidad y calidad. Explica por qué no sería correcto concluir que el negocio mejoró solo porque vendió más.

## Laboratorio visual: economía unitaria y control financiero

### 9.24. Mapa de economía unitaria

~~~mermaid
flowchart TD
 A[Precio neto] --> C[Ingreso por cliente]
 B[Cantidad o frecuencia] --> C
 C --> D[Restar costos variables]
 D --> E[Margen de contribución]
 E --> F[Restar costos fijos]
 F --> G[Resultado operativo]
 G --> H[Impuestos, deuda y otros efectos]
 H --> I[Resultado neto y caja]
~~~

La caja no es igual a la utilidad. El flujo de cobros y pagos puede diferir del reconocimiento contable.

### 9.25. Punto de equilibrio: lectura gráfica conceptual

~~~mermaid
flowchart LR
 A[Costos fijos] --> C[Costos totales]
 B[Costo variable por unidad] --> C
 D[Precio por unidad y volumen] --> E[Ingresos totales]
 C --> F[Comparar ingresos y costos]
 E --> F
 F --> G[Volumen de equilibrio]
~~~

En un gráfico cartesiano, los ingresos parten del origen y crecen con las unidades; los costos totales parten del nivel de costos fijos y crecen según costo variable. Su intersección representa el equilibrio bajo los supuestos del modelo.

### 9.26. Waterfall de precio y margen

| Concepto | Ejemplo |
|---|---:|
| Precio de lista | S/ 250 |
| Descuento comercial | -S/ 20 |
| Precio neto | S/ 230 |
| Costo variable de entrega | -S/ 95 |
| Comisión atribuible | -S/ 15 |
| Contribución unitaria | S/ 120 |

El ejemplo es ilustrativo. Incluir impuestos, devoluciones, logística y costos de canal cuando corresponda.

### 9.27. Dashboard económico

| Indicador | Pregunta directiva |
|---|---|
| Margen bruto | ¿La oferta cubre costo de venta o prestación? |
| Margen de contribución | ¿Cuánto aporta cada venta a costos fijos? |
| CAC | ¿Cuánto cuesta adquirir un cliente? |
| LTV | ¿Qué contribución puede generar en el tiempo? |
| Payback | ¿Cuánto tarda en recuperarse la adquisición? |
| Días de cobro | ¿Cuánto demora en entrar el efectivo? |
| Capital de trabajo | ¿Cuánto dinero exige operar? |
| Caja disponible | ¿Puede sostenerse el plan? |

### 9.28. Análisis de escenarios

| Variable | Conservador | Base | Favorable |
|---|---|---|---|
| Volumen | Menor al plan | Según evidencia central | Mayor, con capacidad |
| Precio neto | Presión de descuento | Nivel esperado | Mejor mezcla |
| Costos | Aumentan | Estables | Eficiencias demostradas |
| Cobranza | Más lenta | Según historial | Mejor cumplimiento |

No asignar probabilidades arbitrarias. Explicar qué señales harían cambiar de escenario.

### 9.29. Cómo piensa un director financiero comercial

No se deja impresionar por facturación aislada. Pregunta cuánto queda después de descuentos, comisiones y costo de entrega; cuándo se cobra; qué inversión exige el crecimiento; y qué pasa si la venta tarda más de lo esperado. Distingue rentabilidad, liquidez y riesgo.

**Idea de Aswath Damodaran, en paráfrasis:** el valor económico depende de flujos futuros, crecimiento y riesgo; las historias empresariales deben traducirse en supuestos verificables.

## Laboratorio visual: economía unitaria y control financiero

### 9.24. Mapa de economía unitaria

~~~mermaid
flowchart TD
 A[Precio neto] --> C[Ingreso por cliente]
 B[Cantidad o frecuencia] --> C
 C --> D[Restar costos variables]
 D --> E[Margen de contribución]
 E --> F[Restar costos fijos]
 F --> G[Resultado operativo]
 G --> H[Impuestos, deuda y otros efectos]
 H --> I[Resultado neto y caja]
~~~

La caja no es igual a la utilidad. El flujo de cobros y pagos puede diferir del reconocimiento contable.

### 9.25. Punto de equilibrio: lectura gráfica conceptual

~~~mermaid
flowchart LR
 A[Costos fijos] --> C[Costos totales]
 B[Costo variable por unidad] --> C
 D[Precio por unidad y volumen] --> E[Ingresos totales]
 C --> F[Comparar ingresos y costos]
 E --> F
 F --> G[Volumen de equilibrio]
~~~

En un gráfico cartesiano, los ingresos parten del origen y crecen con las unidades; los costos totales parten del nivel de costos fijos y crecen según costo variable. Su intersección representa el equilibrio bajo los supuestos del modelo.

### 9.26. Waterfall de precio y margen

| Concepto | Ejemplo |
|---|---:|
| Precio de lista | S/ 250 |
| Descuento comercial | -S/ 20 |
| Precio neto | S/ 230 |
| Costo variable de entrega | -S/ 95 |
| Comisión atribuible | -S/ 15 |
| Contribución unitaria | S/ 120 |

El ejemplo es ilustrativo. Incluir impuestos, devoluciones, logística y costos de canal cuando corresponda.

### 9.27. Dashboard económico

| Indicador | Pregunta directiva |
|---|---|
| Margen bruto | ¿La oferta cubre costo de venta o prestación? |
| Margen de contribución | ¿Cuánto aporta cada venta a costos fijos? |
| CAC | ¿Cuánto cuesta adquirir un cliente? |
| LTV | ¿Qué contribución puede generar en el tiempo? |
| Payback | ¿Cuánto tarda en recuperarse la adquisición? |
| Días de cobro | ¿Cuánto demora en entrar el efectivo? |
| Capital de trabajo | ¿Cuánto dinero exige operar? |
| Caja disponible | ¿Puede sostenerse el plan? |

### 9.28. Análisis de escenarios

| Variable | Conservador | Base | Favorable |
|---|---|---|---|
| Volumen | Menor al plan | Según evidencia central | Mayor, con capacidad |
| Precio neto | Presión de descuento | Nivel esperado | Mejor mezcla |
| Costos | Aumentan | Estables | Eficiencias demostradas |
| Cobranza | Más lenta | Según historial | Mejor cumplimiento |

No asignar probabilidades arbitrarias. Explicar qué señales harían cambiar de escenario.

### 9.29. Cómo piensa un director financiero comercial

No se deja impresionar por facturación aislada. Pregunta cuánto queda después de descuentos, comisiones y costo de entrega; cuándo se cobra; qué inversión exige el crecimiento; y qué pasa si la venta tarda más de lo esperado. Distingue rentabilidad, liquidez y riesgo.

**Idea de Aswath Damodaran, en paráfrasis:** el valor económico depende de flujos futuros, crecimiento y riesgo; las historias empresariales deben traducirse en supuestos verificables.

### 9.30. Ejemplo visual de tablero financiero

Datos ficticios en miles de soles. El objetivo es mostrar cómo comparar ingresos y costos a lo largo de varios meses.

| KPI | Resultado de mayo | Meta ilustrativa |
|---|---:|---:|
| Ingresos | S/ 82 mil | S/ 90 mil |
| Costos variables | S/ 39 mil | S/ 38 mil |
| Gastos fijos | S/ 28 mil | S/ 27 mil |
| Contribución después de costos variables | S/ 43 mil | S/ 52 mil |
| Resultado antes de otros conceptos | S/ 15 mil | S/ 25 mil |

~~~mermaid
xychart-beta
 x-axis ["Ene", "Feb", "Mar", "Abr", "May"]
 y-axis "Miles de S/" 0 --> 100
 bar [42, 50, 61, 73, 82]
 line [35, 44, 54, 66, 76]
~~~

El gráfico representa dos series ilustrativas: ingresos y una referencia de costos totales. En un dashboard real, cada serie debe estar identificada con leyenda, unidad, período y definición contable. La dirección debe investigar por qué el resultado está por debajo de la meta y si la diferencia proviene de volumen, precio, mezcla o costos.
