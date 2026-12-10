# Investigación de mercados: métodos, diseño y análisis

## 1. Investigar para decidir

La investigación de mercados no comienza eligiendo una encuesta. Comienza identificando una decisión que todavía no puede tomarse con suficiente evidencia.

Ejemplo: «¿debemos lanzar una suscripción de mantenimiento para pequeñas flotas?». La investigación debe descubrir cuántas empresas tienen una necesidad recurrente, cómo la resuelven, qué presupuesto manejan, quién decide, qué condiciones exigen y si el proveedor puede atenderlas rentablemente.

## 2. Problema de negocio frente a problema de investigación

- Problema de negocio: decisión que enfrenta la organización.
- Problema de investigación: información necesaria para reducir la incertidumbre de esa decisión.

Una mala formulación produce datos que no ayudan. «Conocer la opinión del cliente» es demasiado amplio. «Identificar los tres factores que más influyen en la renovación de contratos de mantenimiento entre clientes activos y cancelados» es más operativo.

## 3. Diseño de investigación

~~~mermaid
flowchart TD
 A["Decisión empresarial"] --> B["Problema y objetivos"]
 B --> C["Preguntas de investigación"]
 C --> D["Diseño y fuentes"]
 D --> E["Muestra y herramientas"]
 E --> F["Trabajo de campo"]
 F --> G["Limpieza y análisis"]
 G --> H["Hallazgos y limitaciones"]
 H --> I["Decisión o experimento"]
~~~

El diseño puede ser exploratorio, descriptivo o causal.

**Exploratorio:** se utiliza cuando el problema no está suficientemente definido. Entrevistas y observación ayudan a descubrir variables.

**Descriptivo:** mide características, frecuencias y diferencias. Encuestas y datos transaccionales pueden ser útiles.

**Causal:** busca estimar si una intervención produce un efecto. Requiere controlar explicaciones alternativas mediante experimentos o diseños cuasiexperimentales adecuados.

## 4. Métodos cualitativos

### Entrevista semiestructurada

Permite mantener temas comunes y profundizar según las respuestas. Es apropiada para explorar procesos de compra, experiencias, motivaciones y barreras.

**Guion recomendado:**
1. Contexto del participante.
2. Episodio real reciente.
3. Problema y consecuencias.
4. Alternativas utilizadas.
5. Proceso de decisión.
6. Criterios y participantes.
7. Experiencia posterior.

No se debe presentar una solución antes de comprender el problema. Registrar citas textuales con permiso y distinguir la interpretación del investigador.

### Observación contextual

Consiste en observar cómo se realiza una actividad en su entorno. Puede revelar pasos, interrupciones y soluciones informales que el entrevistado olvida mencionar.

Ejemplo: observar cómo una ferretería registra una compra, actualiza existencias y responde una consulta de stock. La observación debe respetar privacidad y no interferir innecesariamente.

### Grupo focal

Reúne participantes para explorar opiniones y lenguaje. Es útil para generar ideas y comparar percepciones, pero no estima porcentajes de mercado ni representa automáticamente a una población.

## 5. Métodos cuantitativos

### Encuesta

Mide variables definidas mediante preguntas estandarizadas. Su calidad depende de:
- Objetivo claro.
- Población definida.
- Marco y método de muestreo.
- Preguntas comprensibles y neutrales.
- Orden lógico.
- Prueba piloto.
- Tasa y patrón de respuesta.
- Análisis adecuado.

**Pregunta deficiente:** «¿Está de acuerdo en que nuestro servicio rápido y económico es excelente?»

Problemas: combina varias afirmaciones, sugiere una respuesta y utiliza términos ambiguos.

**Mejor versión:** «Pensando en su última experiencia, ¿cuánto tiempo transcurrió desde la solicitud hasta la atención?» y «¿Cómo evaluaría el precio en relación con el servicio recibido?».

### Escalas

- Nominal: categorías sin orden.
- Ordinal: categorías ordenadas.
- Intervalo: diferencias interpretables, sin cero absoluto.
- Razón: diferencias y proporciones interpretables con cero real.

No todas las escalas permiten las mismas operaciones estadísticas. Una escala de satisfacción de cinco puntos es ordinal por construcción, aunque algunas prácticas la analicen como aproximación numérica bajo supuestos.

## 6. Muestreo

**Probabilístico:** cada unidad tiene una probabilidad conocida de selección. Incluye aleatorio simple, sistemático, estratificado y por conglomerados.

**No probabilístico:** selección por conveniencia, cuotas, juicio o bola de nieve. Puede ser útil en exploración, pero limita la generalización estadística.

El tamaño de muestra no corrige sesgos de selección. Una encuesta enorme a personas que siguen una marca puede no representar al mercado general.

## 7. Tamaño de muestra para proporciones

Bajo muestreo aleatorio simple, una aproximación común para una proporción es:

n₀ = Z² × p × (1-p) / e²

Donde:
- Z: valor asociado al nivel de confianza.
- p: proporción esperada; si se desconoce, 0.5 maximiza el tamaño calculado.
- e: margen de error absoluto tolerado.

Ejemplo ilustrativo: con 95 % de confianza (Z≈1.96), p=0.5 y e=0.05, n₀≈384. Esto supone muestreo probabilístico simple, respuesta adecuada y medición sin sesgos importantes. En poblaciones finitas puede aplicarse corrección; con conglomerados se debe considerar efecto de diseño.

## 8. Experimentos y pruebas A/B

Un experimento compara resultados bajo intervenciones definidas.

**Elementos:**
- Hipótesis.
- Unidad de asignación.
- Grupo de control.
- Tratamiento.
- Métrica principal.
- Métricas de protección.
- Duración y tamaño muestral.
- Regla de análisis establecida antes de revisar resultados.

Ejemplo: probar dos versiones de una página para una oferta de capacitación. Asignar aleatoriamente visitantes elegibles, mantener iguales los demás elementos y medir solicitudes calificadas, no solo clics.

No detener una prueba cuando aparece un resultado favorable momentáneo. Revisar múltiples métricas y segmentos sin control puede producir falsos positivos.

## 9. Análisis de competencia

No consiste en copiar anuncios. Se estudian:
- Segmentos atendidos.
- Propuesta y posicionamiento.
- Productos y paquetes.
- Precios y condiciones observables.
- Canales.
- Experiencia de compra.
- Fortalezas y debilidades verificables.
- Reseñas y motivos de insatisfacción.
- Sustitutos directos e indirectos.

Las fuentes pueden incluir sitios oficiales, catálogos, registros públicos, entrevistas, observación y reseñas. Se debe diferenciar dato observado de inferencia.

## 10. TAM, SAM y SOM: cálculo ilustrativo

Una empresa ofrece un sistema de inventario para tiendas especializadas.

Supuestos didácticos:
- 10,000 establecimientos potenciales identificados.
- Precio anual estimado: S/ 1,200 por cuenta.
- Cobertura y compatibilidad inicial: 40 %.
- Capacidad comercial realista en el período: 300 cuentas.

Cálculo:
- TAM simplificado: 10,000 × S/ 1,200 = S/ 12,000,000 anuales.
- SAM simplificado: 4,000 × S/ 1,200 = S/ 4,800,000 anuales.
- SOM operativo: 300 × S/ 1,200 = S/ 360,000 anuales.

Estas cifras no son una previsión ni datos de Perú. Son un ejercicio basado en supuestos. Para una estimación seria se debe comprobar número de establecimientos activos, necesidad, duplicados, disposición de pago, competencia, churn, capacidad de implementación y fuentes.

## 11. Análisis de datos

Secuencia recomendada:
1. Verificar origen y fecha.
2. Revisar unidades y definiciones.
3. Detectar duplicados y faltantes.
4. Comprobar valores extremos.
5. Segmentar por variables relevantes.
6. Comparar períodos equivalentes.
7. Separar correlación y causalidad.
8. Presentar incertidumbre.
9. Formular decisiones y datos pendientes.

Una media puede ocultar diferencias. Si el ticket promedio sube, puede deberse a un cambio en la mezcla de clientes y no a que cada segmento gaste más.

## 12. Cómo redactar hallazgos

Estructura útil:
- Hallazgo: qué muestran los datos.
- Evidencia: cifra, fuente y período.
- Interpretación: qué podría significar.
- Limitación: qué no se puede concluir.
- Implicación: qué decisión merece evaluarse.
- Siguiente validación: qué información falta.

## 13. Errores frecuentes

- Empezar con una herramienta y no con una pregunta.
- Encuestar a una muestra de conveniencia y generalizar.
- Formular preguntas dirigidas.
- Confundir intención declarada con compra real.
- Usar un TAM sin comprobar compradores.
- Ignorar no respuestas.
- Comparar períodos estacionales distintos.
- presentar hipótesis como conclusiones.

## 14. Referencias

- Malhotra, N. K. *Marketing Research: An Applied Orientation*.
- Churchill, G. A. y Iacobucci, D. *Marketing Research: Methodological Foundations*.
- Dillman, D. A., Smyth, J. D. y Christian, L. M. *Internet, Phone, Mail, and Mixed-Mode Surveys*.
- Creswell, J. W. y Creswell, J. D. *Research Design*.
- AAPOR, *Best Practices for Survey Research*.

[Volver a la biblioteca avanzada](./00-como-estudiar-y-usar-el-manual.md).

## 15. Cómo formular un problema de investigación sólido

Un problema útil contiene población, fenómeno, contexto y decisión. Por ejemplo: «La empresa no sabe por qué las pequeñas clínicas que solicitan una demostración no contratan el sistema de citas». Esto delimita un grupo y un comportamiento.

A partir de allí se pueden formular objetivos:
- describir las etapas de evaluación;
- identificar objeciones frecuentes;
- comparar conversiones por tamaño de clínica;
- estimar la importancia de integración, precio y soporte;
- proponer una prueba para reducir fricción.

Evitar objetivos que ya presuponen la causa, como «demostrar que el precio es demasiado alto». La investigación debe permitir que la hipótesis resulte falsa.

## 16. Validez, confiabilidad y calidad de medición

La **validez** pregunta si el instrumento mide el concepto que se pretende medir. Una encuesta de satisfacción que solo pregunta por rapidez no representa toda la experiencia.

La **confiabilidad** se relaciona con la consistencia de la medición. Un instrumento puede producir resultados consistentes y, aun así, medir el concepto equivocado.

La **validez de contenido** revisa si los ítems cubren las dimensiones relevantes. La **validez de constructo** examina si la medición se comporta como cabría esperar para el concepto teórico. La **validez de criterio** compara la medición con un criterio externo pertinente.

Para mejorar calidad:
1. Definir el concepto y sus dimensiones.
2. Redactar ítems observables.
3. Revisar lenguaje con personas del público.
4. Realizar prueba piloto.
5. Detectar preguntas ambiguas o dobles.
6. Analizar no respuesta y patrones de respuesta.
7. Documentar límites de interpretación.

## 17. Sesgos de investigación

- **Sesgo de selección:** quienes participan difieren de quienes no participan.
- **Sesgo de no respuesta:** la probabilidad de responder está relacionada con el tema estudiado.
- **Sesgo de recuerdo:** el participante no recuerda con precisión una experiencia pasada.
- **Deseabilidad social:** responde lo que considera aceptable.
- **Efecto del entrevistador:** la forma de preguntar influye en la respuesta.
- **Sesgo de confirmación:** el investigador presta más atención a información que apoya su hipótesis.
- **Sesgo de supervivencia:** se estudia a quienes permanecieron y se ignora a quienes abandonaron.

Una muestra grande no elimina automáticamente estos sesgos. La calidad depende del diseño y del proceso de selección.

## 18. Cómo analizar entrevistas cualitativas

Una ruta de análisis temática puede seguir estos pasos:
1. Transcribir o resumir con fidelidad.
2. Leer el material completo.
3. Marcar unidades de significado.
4. Crear códigos iniciales con definiciones.
5. Agrupar códigos en temas.
6. Buscar casos que contradigan el patrón.
7. Comparar grupos y contextos.
8. Seleccionar citas que ilustren, sin sustituir el análisis.
9. Explicar cómo se llegó a la interpretación.

Ejemplo: varias personas dicen «no sabía qué incluía el precio». Puede codificarse como falta de transparencia de alcance. Antes de concluir que el precio es alto, revisar si la dificultad está en la información, en costos adicionales o en valor percibido.

## 19. Estadística descriptiva e inferencial para investigación comercial

La estadística descriptiva resume lo observado:
- media y mediana para tendencia central;
- rango y desviación estándar para dispersión;
- frecuencias y proporciones para categorías;
- percentiles para distribución.

La media puede distorsionarse por valores extremos; por eso conviene revisar también mediana y distribución.

La estadística inferencial estima incertidumbre al generalizar desde una muestra. Un intervalo de confianza no significa que el parámetro tenga una probabilidad del 95 % de estar dentro de un intervalo ya calculado bajo la interpretación frecuentista; expresa el comportamiento del procedimiento en muestreos repetidos bajo sus supuestos.

El valor p no mide la probabilidad de que la hipótesis nula sea verdadera ni la importancia comercial del efecto. Debe interpretarse junto con tamaño del efecto, intervalo de confianza, diseño y calidad de datos.

## 20. Diferencia entre asociación y causalidad

Si quienes reciben más correos compran más, no se puede concluir inmediatamente que los correos causaron la compra. Puede que los clientes más interesados reciban más comunicaciones. Esta variable previa sería una explicación alternativa.

Para evaluar causalidad:
- experimento aleatorio cuando sea viable;
- grupo de control comparable;
- asignación clara de tratamiento;
- medición previa y posterior;
- control de contaminación;
- análisis de pérdidas y cumplimiento.

Cuando no es posible aleatorizar, pueden considerarse diseños cuasiexperimentales, como diferencias en diferencias o discontinuidad de regresión, siempre que se justifiquen sus supuestos. Ninguna técnica estadística compensa una pregunta mal definida.

## 21. Triangulación de fuentes

Triangular significa contrastar una pregunta con fuentes o métodos distintos. Por ejemplo:
- entrevistas para conocer motivos;
- registros CRM para observar etapas;
- encuestas para medir frecuencia de opiniones;
- datos de facturación para verificar comportamiento;
- observación para comprender el proceso real.

Si las fuentes discrepan, no se debe ocultar la contradicción. Puede indicar que las personas recuerdan de forma distinta, que el sistema registra mal o que existen segmentos con experiencias diferentes.

## 22. Informe de investigación que sí sirve para decidir

Cada hallazgo debe contener:
- pregunta que responde;
- población y período;
- fuente y método;
- resultado;
- interpretación;
- limitación;
- implicación;
- siguiente acción de validación.

No presentar porcentajes sin denominador. «El 60 % está insatisfecho» requiere explicar cuántas personas respondieron, a quiénes representan, qué pregunta se hizo y cuándo.

## 15. Cómo formular un problema de investigación sólido

Un problema útil contiene población, fenómeno, contexto y decisión. Por ejemplo: «La empresa no sabe por qué las pequeñas clínicas que solicitan una demostración no contratan el sistema de citas». Esto delimita un grupo y un comportamiento.

A partir de allí se pueden formular objetivos:
- describir las etapas de evaluación;
- identificar objeciones frecuentes;
- comparar conversiones por tamaño de clínica;
- estimar la importancia de integración, precio y soporte;
- proponer una prueba para reducir fricción.

Evitar objetivos que ya presuponen la causa, como «demostrar que el precio es demasiado alto». La investigación debe permitir que la hipótesis resulte falsa.

## 16. Validez, confiabilidad y calidad de medición

La **validez** pregunta si el instrumento mide el concepto que se pretende medir. Una encuesta de satisfacción que solo pregunta por rapidez no representa toda la experiencia.

La **confiabilidad** se relaciona con la consistencia de la medición. Un instrumento puede producir resultados consistentes y, aun así, medir el concepto equivocado.

La **validez de contenido** revisa si los ítems cubren las dimensiones relevantes. La **validez de constructo** examina si la medición se comporta como cabría esperar para el concepto teórico. La **validez de criterio** compara la medición con un criterio externo pertinente.

Para mejorar calidad:
1. Definir el concepto y sus dimensiones.
2. Redactar ítems observables.
3. Revisar lenguaje con personas del público.
4. Realizar prueba piloto.
5. Detectar preguntas ambiguas o dobles.
6. Analizar no respuesta y patrones de respuesta.
7. Documentar límites de interpretación.

## 17. Sesgos de investigación

- **Sesgo de selección:** quienes participan difieren de quienes no participan.
- **Sesgo de no respuesta:** la probabilidad de responder está relacionada con el tema estudiado.
- **Sesgo de recuerdo:** el participante no recuerda con precisión una experiencia pasada.
- **Deseabilidad social:** responde lo que considera aceptable.
- **Efecto del entrevistador:** la forma de preguntar influye en la respuesta.
- **Sesgo de confirmación:** el investigador presta más atención a información que apoya su hipótesis.
- **Sesgo de supervivencia:** se estudia a quienes permanecieron y se ignora a quienes abandonaron.

Una muestra grande no elimina automáticamente estos sesgos. La calidad depende del diseño y del proceso de selección.

## 18. Cómo analizar entrevistas cualitativas

Una ruta de análisis temática puede seguir estos pasos:
1. Transcribir o resumir con fidelidad.
2. Leer el material completo.
3. Marcar unidades de significado.
4. Crear códigos iniciales con definiciones.
5. Agrupar códigos en temas.
6. Buscar casos que contradigan el patrón.
7. Comparar grupos y contextos.
8. Seleccionar citas que ilustren, sin sustituir el análisis.
9. Explicar cómo se llegó a la interpretación.

Ejemplo: varias personas dicen «no sabía qué incluía el precio». Puede codificarse como falta de transparencia de alcance. Antes de concluir que el precio es alto, revisar si la dificultad está en la información, en costos adicionales o en valor percibido.

## 19. Estadística descriptiva e inferencial para investigación comercial

La estadística descriptiva resume lo observado:
- media y mediana para tendencia central;
- rango y desviación estándar para dispersión;
- frecuencias y proporciones para categorías;
- percentiles para distribución.

La media puede distorsionarse por valores extremos; por eso conviene revisar también mediana y distribución.

La estadística inferencial estima incertidumbre al generalizar desde una muestra. Un intervalo de confianza no significa que el parámetro tenga una probabilidad del 95 % de estar dentro de un intervalo ya calculado bajo la interpretación frecuentista; expresa el comportamiento del procedimiento en muestreos repetidos bajo sus supuestos.

El valor p no mide la probabilidad de que la hipótesis nula sea verdadera ni la importancia comercial del efecto. Debe interpretarse junto con tamaño del efecto, intervalo de confianza, diseño y calidad de datos.

## 20. Diferencia entre asociación y causalidad

Si quienes reciben más correos compran más, no se puede concluir inmediatamente que los correos causaron la compra. Puede que los clientes más interesados reciban más comunicaciones. Esta variable previa sería una explicación alternativa.

Para evaluar causalidad:
- experimento aleatorio cuando sea viable;
- grupo de control comparable;
- asignación clara de tratamiento;
- medición previa y posterior;
- control de contaminación;
- análisis de pérdidas y cumplimiento.

Cuando no es posible aleatorizar, pueden considerarse diseños cuasiexperimentales, como diferencias en diferencias o discontinuidad de regresión, siempre que se justifiquen sus supuestos. Ninguna técnica estadística compensa una pregunta mal definida.

## 21. Triangulación de fuentes

Triangular significa contrastar una pregunta con fuentes o métodos distintos. Por ejemplo:
- entrevistas para conocer motivos;
- registros CRM para observar etapas;
- encuestas para medir frecuencia de opiniones;
- datos de facturación para verificar comportamiento;
- observación para comprender el proceso real.

Si las fuentes discrepan, no se debe ocultar la contradicción. Puede indicar que las personas recuerdan de forma distinta, que el sistema registra mal o que existen segmentos con experiencias diferentes.

## 22. Informe de investigación que sí sirve para decidir

Cada hallazgo debe contener pregunta que responde, población y período, fuente y método, resultado, interpretación, limitación, implicación y siguiente acción de validación.

No presentar porcentajes sin denominador. «El 60 % está insatisfecho» requiere explicar cuántas personas respondieron, a quiénes representan, qué pregunta se hizo y cuándo.

## Atlas visual: diseño de investigación y calidad de evidencia

### De la decisión a la evidencia

~~~mermaid
flowchart TD
 A[Decisión de negocio] --> B[Pregunta investigable]
 B --> C[Unidad de análisis y población]
 C --> D[Diseño: cualitativo, cuantitativo o mixto]
 D --> E[Muestra e instrumento]
 E --> F[Recolección y control de calidad]
 F --> G[Análisis]
 G --> H[Interpretación y limitaciones]
 H --> I[Decisión o nueva pregunta]
~~~

### Selección del método según la pregunta

| Si se necesita… | Método útil | Qué no puede concluirse automáticamente |
|---|---|---|
| Comprender motivos | Entrevistas y observación | Frecuencia poblacional |
| Medir distribución | Encuesta con muestra apropiada | Causalidad |
| Describir conducta | Registros y analítica | Motivos internos |
| Estimar efecto | Experimento o diseño cuasiexperimental | Generalización sin revisar contexto |
| Comprender proceso completo | Métodos mixtos | Que toda fuente tenga igual calidad |

### Comparación de diseños experimentales

| Diseño | Asignación | Fortaleza | Amenaza frecuente |
|---|---|---|---|
| A/B aleatorizado | Aleatoria | Comparabilidad esperada | Contaminación o baja potencia |
| Antes-después | Sin control necesariamente | Sencillo de ejecutar | Estacionalidad y otros cambios |
| Diferencias en diferencias | Grupos y períodos | Puede estimar efecto bajo supuestos | Tendencias previas no paralelas |
| Discontinuidad | Umbral de asignación | Comparación cerca del corte | Manipulación del umbral |

### Tablero de calidad de investigación

Registrar cobertura de muestra, tasa de respuesta, datos faltantes, duplicados, consistencia, desviaciones del protocolo, documentación de variables y reproducibilidad. Una muestra grande no compensa una población mal definida.

### Cómo piensa una persona investigadora senior

No confunde precisión numérica con verdad. Revisa cómo se obtuvo el dato, quién quedó fuera, qué cambió durante el período y qué explicaciones rivales existen. Presenta el grado de confianza y limita la conclusión al diseño utilizado.

**Idea de Donald Campbell y Julian Stanley, en paráfrasis:** la validez de una conclusión depende del diseño y de las explicaciones alternativas que se hayan podido descartar; el nombre de una técnica no elimina las amenazas.
