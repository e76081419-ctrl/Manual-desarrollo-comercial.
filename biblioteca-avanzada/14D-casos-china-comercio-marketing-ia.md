# 14D. Laboratorio China: cómo se está aplicando la IA al comercio, marketing y ventas

**Objetivo:** estudiar casos reales de empresas chinas para entender modelos de negocio, arquitectura, canales, operaciones y aprendizajes transferibles. No se trata de copiar aplicaciones sin contexto, sino de descubrir cómo conectan tecnología, distribución y transacciones.

## 1. Por qué estudiar China

China es un laboratorio relevante por la combinación de:
- plataformas de comercio electrónico de gran escala;
- superapps con pagos y servicios;
- redes sociales y video corto;
- transmisiones en vivo y comercio social;
- logística y distribución;
- modelos de IA propios;
- agentes integrados a operaciones;
- herramientas para comerciantes y marcas.

La ventaja no es solamente que existan modelos de IA. Es que algunas plataformas controlan varias partes del recorrido: contenido, descubrimiento, catálogo, pago, entrega y postventa.

### 1.1. El sistema de comercio integrado

~~~mermaid
flowchart TD
 A[Modelo de IA] --> B[Asistente conversacional]
 B --> C[Descubrimiento y contenido]
 C --> D[Catálogo y recomendación]
 D --> E[Agente comercial]
 E --> F[Pago y pedido]
 F --> G[Logística]
 G --> H[Postventa]
 H --> I[Datos de recompra]
 I --> B
 J[Publicidad y creadores] --> C
 K[CRM y preferencias autorizadas] --> B
 K --> D
~~~

**Pregunta estratégica:** ¿qué sucede cuando una misma plataforma puede descubrir al cliente, recomendar un producto, ejecutar la compra y gestionar la entrega?

La respuesta es que puede reducir fricción, aprovechar contexto y medir más partes del recorrido. También concentra poder, datos y dependencia en un ecosistema.

---

## 2. Alibaba: del modelo Qwen al sistema comercial completo

### 2.1. Piezas del ecosistema

| Producto o activo | Función general | Aplicación comercial |
|---|---|---|
| Qwen | Familia de modelos | Comprender, razonar, generar y apoyar agentes |
| Qwen App | Aplicación conversacional | Descubrimiento y tareas de usuarios |
| Taobao / Tmall | Comercio electrónico | Catálogo, vendedores, reseñas y transacciones |
| Qwen Shopping Assistant | Asistencia de compra | Comparar opciones y apoyar pedidos |
| QwenWork E-Commerce | Herramienta de operación para comerciantes | Marketing, contenido, publicidad y tableros |
| Wukong | Plataforma empresarial de agentes | Orquestar tareas y sistemas |
| Alipay | Pagos y servicios | Cierre transaccional y servicios asociados |
| 1688 | Ecosistema mayorista | Proveedores y abastecimiento |

### 2.2. Qwen como interfaz de compra

Alibaba anunció en mayo de 2026 la integración de Qwen con el catálogo completo de Taobao y Tmall, permitiendo que los usuarios exploren, comparen, hagan pedidos y gestionen entregas mediante conversación. La empresa informó que el acceso cubría más de cuatro mil millones de productos y que los agentes podían apoyar pedidos, logística y postventa. [Fuente primaria: Alibaba, 11 mayo 2026](https://home.alibabagroup.com/en-US/document-1991231293551017984)

~~~mermaid
flowchart TD
 A[Usuario describe necesidad] --> B[Qwen pregunta presupuesto y preferencias]
 B --> C[Consulta catálogo y reseñas]
 C --> D[Compara alternativas]
 D --> E[Explica recomendación]
 E --> F[Usuario confirma]
 F --> G[Pedido y seguimiento]
 G --> H[Postventa]
~~~

**Qué cambia respecto a un buscador:** el usuario puede explicar una situación y recibir una comparación contextual, no solo una lista de palabras coincidentes.

### 2.3. QwenWork E-Commerce: IA para administrar tiendas

Alibaba Cloud informó en octubre de 2026 que QwenWork E-Commerce estaba en beta por invitación en China. El producto se describió como un espacio para reunir datos de ventas, inventario y gasto publicitario de varias tiendas, proponer planes de productos, campañas y transmisiones en vivo, detectar bajo rendimiento y producir imágenes y textos comerciales en lote. [Fuente primaria: Alibaba Cloud, 14 octubre 2026](https://www.alibabacloud.com/blog/qwenwork-unveiled-e-commerce-tool-to-help-merchants-in-china-boost-efficiency_603637)

~~~mermaid
flowchart TD
 A[Datos de ventas] --> E[Agente de operaciones]
 B[Inventario] --> E
 C[Publicidad] --> E
 D[Tendencias sociales] --> E
 E --> F[Plan de producto]
 E --> G[Plan de campaña]
 E --> H[Plan de livestream]
 E --> I[Creatividades y fichas]
 F --> J[Revisión del comerciante]
 G --> J
 H --> J
 I --> J
 J --> K[Publicación y medición]
~~~

**Qué debe aprender una empresa:** un comerciante no necesita abrir cinco paneles para descubrir que un producto está perdiendo rotación. Puede tener un tablero unificado que relacione inventario, ventas, publicidad y contenido.

### 2.4. Wukong: agentes empresariales

Alibaba presentó Wukong en marzo de 2026 como una plataforma empresarial que coordina agentes y puede trabajar con computadoras, navegadores y sistemas en la nube. La empresa describió integraciones progresivas con DingTalk, Taobao, Tmall, 1688, Alipay y Alibaba Cloud, y casos de uso como diseño de tiendas, gestión de proveedores y tareas administrativas. El anuncio inicial indicó beta por invitación. [Fuente primaria: Alibaba, 17 marzo 2026](https://www.alibabagroup.com/en-US/document-1971078136456019968)

**Lección de arquitectura:** un agente empresarial no debe vivir aislado en una ventana de chat. Necesita conectarse a documentos, procesos, permisos y sistemas donde el trabajo sucede.

### 2.5. Preguntas para analizar Alibaba

1. ¿Qué información del catálogo necesita el agente?
2. ¿Cómo se actualiza el inventario?
3. ¿Qué parte de la compra requiere confirmación?
4. ¿Qué datos de reseñas y compras se pueden utilizar legalmente?
5. ¿Qué pasa si el producto recomendado no está disponible?
6. ¿Cómo se calcula el impacto de una campaña en margen y no solo en ventas?

---

## 3. ByteDance: Doubao, Douyin y Ocean Engine

ByteDance reúne varias piezas: Doubao como asistente de IA en China, Doubao Work para tareas de productividad, Douyin E-commerce para comercio a través de contenido y Ocean Engine como plataforma de marketing digital. La empresa presenta estos productos en su catálogo oficial. [ByteDance: Products and Services](https://www.bytedance.com/products-services?locale=en)

### 3.1. El modelo contenido-descubrimiento-compra

~~~mermaid
flowchart TD
 A[Contenido corto o livestream] --> B[Interés del usuario]
 B --> C[Recomendación y búsqueda]
 C --> D[Consulta o asistente]
 D --> E[Producto y oferta]
 E --> F[Compra]
 F --> G[Entrega y servicio]
 G --> H[Datos de comportamiento]
 H --> C
~~~

### 3.2. Cómo puede intervenir la IA

| Etapa | Aplicación |
|---|---|
| Investigación | Detectar temas y preguntas de usuarios |
| Creatividad | Proponer guiones, imágenes y videos |
| Personalización | Adaptar mensajes por contexto |
| Publicidad | Analizar rendimiento y proponer distribución |
| Atención | Responder consultas y clasificar intención |
| Conversión | Recomendar producto y aclarar condiciones |
| Medición | Conectar visualizaciones, consultas y ventas |

### 3.3. Qué observar en el comercio basado en contenido

- ¿El video demuestra el producto o solo entretiene?
- ¿El creador tiene credibilidad y conocimiento?
- ¿El precio y las condiciones están visibles?
- ¿La conversación responde dudas reales?
- ¿El inventario puede sostener la demanda?
- ¿La atribución conecta contenido con venta?
- ¿La postventa cumple lo prometido?

### 3.4. Lección para Latinoamérica

La oportunidad no es copiar Douyin literalmente. Es diseñar un circuito donde un contenido útil genera descubrimiento, una conversación resuelve dudas, una oferta transparente facilita la compra y el seguimiento construye recurrencia.

---

## 4. Tencent: Weixin, Mini Shops y Xiaowei

Tencent describe un ecosistema que combina mensajería, cuentas oficiales, video, mini programas, mini tiendas, búsqueda y pagos. Su documento corporativo de 2026 informa que la IA ya se aplica a búsqueda, recomendación de productos, atención al cliente y publicidad. También indica que Xiaowei estaba en una prueba de prototipo a pequeña escala como agente contextual dentro de Weixin. [Documento corporativo de Tencent, 2026](https://www.tencent.com/wp-content/uploads/2026/10/c700_Joshua-PS-Publication-Announcement.pdf)

### 4.1. El circuito social y comercial

~~~mermaid
flowchart LR
 A[Contenido y comunidad] --> B[Cuenta oficial o video]
 B --> C[Mini programa o mini tienda]
 C --> D[Asistente y recomendación]
 D --> E[Pago]
 E --> F[Atención y postventa]
 F --> G[Relación y recompra]
~~~

### 4.2. Aprendizajes

1. Una conversación puede ser una puerta de entrada a una compra.
2. El contenido puede conducir directamente a una tienda.
3. El pago y la atención integrados reducen pasos.
4. La recomendación puede aprovechar señales de intereses y contenido, siempre bajo controles de privacidad.
5. La relación con el cliente puede continuar dentro del ecosistema.

**Advertencia:** Xiaowei fue descrito como prototipo de pequeña escala, no como un producto general disponible para todas las empresas.

---

## 5. Baidu: agentes de marketing y humanos digitales

Baidu describe servicios de marketing nativos de IA, agentes que aclaran la intención mediante conversaciones de varias rondas y humanos digitales para transmisiones en vivo. También presenta una plataforma de marketing que conecta compra de medios y funcionalidades de CRM. [Baidu: General Business](https://ir.baidu.com/baidu-general-business/)

### 5.1. De anuncio a lead calificado

~~~mermaid
flowchart TD
 A[Anuncio o búsqueda] --> B[Agente conversa]
 B --> C[Pregunta necesidad]
 C --> D[Pregunta presupuesto y plazo]
 D --> E[Comprueba encaje]
 E --> F[Registra información permitida]
 F --> G[Entrega lead contextualizado]
 G --> H[Vendedor continúa]
~~~

### 5.2. Preguntas que mejoran la calificación

- ¿Qué problema desea resolver?
- ¿Qué resultado necesita?
- ¿En qué plazo?
- ¿Qué características son indispensables?
- ¿Qué presupuesto o rango está considerando?
- ¿Quién participa en la decisión?
- ¿Qué información adicional necesita antes de conversar con un asesor?

El agente no debe acosar al usuario ni exigir datos que no sean necesarios.

### 5.3. Humanos digitales

Un avatar puede presentar información, responder preguntas frecuentes o mantener una transmisión. Sin embargo, se deben definir:
- identidad y divulgación de que es sintético;
- guiones aprobados;
- actualización de precios;
- manejo de preguntas inesperadas;
- derivación a una persona;
- derechos de imagen y voz;
- monitoreo de afirmaciones y promesas.

---

## 6. JD.com: compra asistida, livestream y logística

JD comunicó que durante Singles' Day 2026 utilizó asistentes de compra, avatares digitales en transmisiones y sistemas de IA para operaciones logísticas. La empresa informó de más de 20,000 avatares en transmisiones durante la campaña y de usos de su aplicación JoyAI para recomendaciones y pedidos conversacionales. [JD.com: Singles' Day 2026](https://jdcorporateblog.com/jd-coms-2026-singles-day-grand-promotion-ai-services-and-omnichannel-retail/)

### 6.1. La IA en tres capas

| Capa | Ejemplo |
|---|---|
| Frontstage | Asistente de compra y avatar comercial |
| Operación | Recomendación, atención y gestión de pedidos |
| Backstage | Previsión, logística y coordinación de entregas |

~~~mermaid
flowchart TD
 A[Consumidor] --> B[Asistente de compra]
 B --> C[Catálogo y pedido]
 C --> D[Inventario]
 D --> E[Planificación logística]
 E --> F[Entrega]
 F --> G[Servicio postventa]
 H[Modelo de demanda] --> D
 H --> E
~~~

**Lección:** una promesa comercial solo es buena si la operación puede cumplirla. La IA de ventas y la IA logística deben compartir datos y objetivos.

---

## 7. Meituan: el agente que delega tareas

Harvard Business Review analizó el caso Xiaomei de Meituan y describió el cambio desde un chatbot que responde a un agente que interpreta una solicitud, utiliza preferencias y puede coordinar una tarea de servicio. [HBR, abril 2026](https://hbr.org/2026/04/research-what-chinas-ai-agents-reveal-about-the-future-of-commerce)

### Ejemplo conceptual

Una persona pide que se repita su pedido habitual, pero con una condición de horario. El agente necesita:
1. reconocer la intención;
2. consultar historial permitido;
3. comprobar disponibilidad;
4. mostrar precio y condiciones;
5. confirmar la orden;
6. ejecutar el pedido;
7. confirmar entrega y gestionar incidencias.

### Pregunta estratégica

¿El cliente quiere una recomendación o quiere delegar una tarea? Esa diferencia determina si diseñamos un chatbot informativo o un agente transaccional.

---

## 8. Kuaishou: generación de video y optimización de contenido

Kuaishou informó en sus resultados del tercer trimestre de 2026 sobre Kling y la integración de IA en marketing y e-commerce mediante generación de contenido, recomendación, pujas inteligentes y agentes de modelos de recomendación. [Kuaishou Q3 2026](https://ir.kuaishou.com/news-releases/news-release-details/kuaishou-technology-announces-third-quarter-2026-unaudited/)

### 8.1. De creatividad a optimización

~~~mermaid
flowchart TD
 A[Brief de producto] --> B[Modelo genera variantes]
 B --> C[Revisión humana]
 C --> D[Prueba de creatividades]
 D --> E[Motor de recomendación]
 E --> F[Distribución]
 F --> G[Resultados por audiencia]
 G --> H[Aprendizaje y nueva variante]
 H --> B
~~~

La generación de video puede reducir tiempos de producción, pero no demuestra por sí sola que una campaña venda. Se necesita medir conversión, margen, retención y derechos de uso.

---

## 9. Qué copiar, qué adaptar y qué no copiar

| Aprendizaje observado | Adaptación posible | No copiar sin revisar |
|---|---|---|
| Compra conversacional | Asistente que aclara necesidad y compara opciones | Autorización automática de pagos |
| Contenido a comercio | Video educativo con enlace y seguimiento | Promesas exageradas de creadores |
| Agentes de tienda | Análisis de catálogo e inventario | Acceso sin límites a la tienda |
| Humanos digitales | Avatar para preguntas frecuentes y horarios extendidos | Suplantación o identidad no divulgada |
| Marketing automatizado | Pruebas controladas y optimización | Gastos publicitarios sin límites |
| Superapp | Integración de canales y atención | Depender de una plataforma cerrada |
| Recomendación | Comparación transparente por necesidad | Recomendar solo por comisión |
| Logística predictiva | Pronóstico de demanda | Prometer tiempos sin capacidad real |

## 10. Proyecto de investigación comparativa

Escoge una empresa china y una empresa de otro mercado que resuelvan una necesidad parecida.

Completa:

| Dimensión | Empresa china | Empresa comparada |
|---|---|---|
| Cliente objetivo | | |
| Modelo de IA | | |
| Aplicación | | |
| Canales | | |
| Datos utilizados | | |
| Acciones automatizadas | | |
| Integración con pagos | | |
| Integración logística | | |
| Estado del producto | | |
| Métricas reportadas | | |
| Riesgos | | |
| Aprendizaje aplicable | | |

### Preguntas de investigación avanzada

1. ¿Qué ventaja proviene del modelo y cuál del ecosistema?
2. ¿Qué datos hacen que la recomendación sea útil?
3. ¿Qué parte de la operación sigue siendo humana?
4. ¿Qué sucede cuando el agente falla?
5. ¿Cómo se evita la manipulación comercial?
6. ¿Qué inversión exige replicar el sistema?
7. ¿Qué parte podría desarrollarse en una empresa pequeña de Perú?

**Conclusión del laboratorio:** la ventaja competitiva no está en tener más agentes. Está en conectar bien la inteligencia con el producto, los datos, la distribución, el servicio y la confianza.

[Volver al volumen 14A](./14A-panorama-mundial-china-modelos-productos-2026.md) · [Volver al volumen 14](./14-inteligencia-artificial-automatizacion-comercial.md)

## 3.5. Actualización: Doubao Shopping en prueba limitada

A finales de noviembre de 2026, reportes de medios tecnológicos describieron una prueba limitada de una entrada «Doubao Shopping» dentro de Doubao, conectada con el ecosistema de Douyin E-commerce. La experiencia se describió como una mezcla de catálogo, comparación conversacional y acceso a la tienda.

Un análisis de producto publicado por 36Kr observó que, durante las pruebas, el asistente ayudaba a resumir y comparar productos, pero no se comportaba en todos los escenarios como un agente plenamente autónomo: algunas acciones y cambios de pantalla seguían dependiendo del usuario, y se reportaron dificultades de continuidad de contexto en ciertas interacciones. [36Kr: evaluación de Doubao Shopping](https://eu.36kr.com/en/p/4096118265288328) · [Ebrun: prueba beta de Doubao Shopping](https://english.ebrun.com/20261125/722997.shtml)

**Lección profesional:** no confundir una interfaz de compra conversacional con autonomía completa. Evaluar por separado recomendación, memoria de contexto, carrito, pago, postventa y autorización.

## 4.4. Tmall Business Advisor y Dianxiaomi: agentes para el comerciante

Alibaba informó en marzo de 2026 que Tmall ampliaría las capacidades agénticas de Business Advisor para apoyar análisis de tiendas, colocación de anuncios, servicio al cliente y procesos posteriores a la venta. También comunicó que Dianxiaomi, su herramienta de atención con IA, había sido probada por 200,000 comerciantes y que la empresa reportaba un aumento de conversión del 30% en ese piloto. Esta cifra es un resultado reportado por Alibaba y no una evaluación independiente controlada. [Alibaba: Tmall merchant agentic capabilities, 27 marzo 2026](https://home.alibabagroup.com/en-US/document-1975267612359131136)

**Qué aprender:** los agentes no solo atienden al comprador. También pueden trabajar para el comerciante: inspeccionar la tienda, analizar ventas, preparar anuncios, producir materiales y resolver tareas de postventa.

## 5.1. Tencent AIM+: IA para optimización de publicidad

En su documentación corporativa de 2026, Tencent describió AIM+ como una solución automatizada de gestión de campañas que ayuda a los anunciantes a ejecutar y ajustar la compra de medios en su inventario publicitario. Tencent informó que AIM+ representaba aproximadamente el 30% del gasto de servicios de marketing de sus anunciantes en el primer trimestre de 2026. Se trata de una cifra comunicada por la propia compañía y debe leerse como dato de adopción de su plataforma, no como prueba independiente de incremento de rentabilidad. [Tencent: documento corporativo 2026](https://www.tencent.com/wp-content/uploads/2026/10/c700_Joshua-PS-Publication-Announcement.pdf)

**Qué aprender:** la IA puede intervenir en la selección de inventario publicitario, pujas, recomendación y optimización de campañas. El anunciante debe seguir midiendo margen incremental, calidad de cliente y atribución.
