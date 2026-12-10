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