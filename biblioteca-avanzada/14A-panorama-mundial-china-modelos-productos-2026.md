# 14A. Panorama mundial de IA comercial: modelos, plataformas, productos y China

**Corte de investigación: 10 de diciembre de 2026.** Este documento describe señales y productos anunciados o documentados durante 2026. Los estados de disponibilidad pueden cambiar por país, plan, idioma, sector o modalidad de acceso.

## 1. Qué está cambiando en el mercado mundial

La IA está pasando de ser una herramienta que ayuda a crear contenido a convertirse en una capa de interacción entre consumidores, marcas, comercios y sistemas empresariales.

Cinco transformaciones destacan:

1. **La búsqueda se vuelve conversacional.** El usuario describe una necesidad, sus restricciones y su presupuesto; la IA investiga y compara.
2. **El comercio se vuelve agéntico.** Algunos sistemas no solo recomiendan: pueden preparar carritos, consultar inventario, gestionar pedidos o ejecutar compras dentro de integraciones autorizadas.
3. **El marketing se vuelve más automatizado y medible.** Los agentes ayudan a detectar oportunidades, crear campañas, personalizar mensajes y optimizar presupuestos.
4. **Las empresas conectan agentes con sistemas reales.** CRM, ERP, inventario, pagos, documentos, atención y analítica pasan a ser parte de un flujo.
5. **La ventaja se desplaza hacia los datos, la distribución y la confianza.** Un modelo potente sin información actualizada ni acceso a operaciones puede ser menos útil que un modelo integrado en un ecosistema comercial.

### 1.1. El nuevo recorrido de compra

~~~mermaid
flowchart TD
 A[Persona expresa una necesidad] --> B[Asistente interpreta intención]
 B --> C[Pregunta por presupuesto y preferencias]
 C --> D[Busca productos y servicios]
 D --> E[Compara precio, calidad y disponibilidad]
 E --> F[Explica opciones y condiciones]
 F --> G{¿Puede ejecutar la transacción?}
 G -->|No| H[Deriva a tienda o vendedor]
 G -->|Sí, con autorización| I[Prepara carrito y pago]
 I --> J[Confirmación del usuario]
 J --> K[Pedido y seguimiento]
 K --> L[Postventa y aprendizaje]
~~~

La diferencia con el e-commerce tradicional es que el usuario puede iniciar con una necesidad abierta en lugar de escribir palabras clave y navegar categorías. La empresa debe preparar información que tanto las personas como los agentes puedan interpretar correctamente.

### 1.2. Señales cuantitativas de 2026: cómo leerlas sin exagerar

- En una encuesta de McKinsey realizada en junio de 2026 a aproximadamente 21,000 consumidores de 11 mercados, el 61% de las personas encuestadas había utilizado herramientas de IA para compras en los tres meses anteriores. La misma investigación señala que más de la mitad de los consumidores globales encuestados utilizaba IA para comprar y que, entre usuarios de IA, la búsqueda mediante IA tenía una influencia reportada tres veces mayor que la búsqueda tradicional. Estos resultados describen la muestra y no deben extrapolarse automáticamente a todos los países o categorías. [McKinsey: Who wins when AI does the shopping?](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/who-wins-when-ai-does-the-shopping-new-evidence-on-agentic-commerce)
- En su encuesta B2B de 2026, McKinsey analizó a cerca de 4,000 compradores y vendedores de 13 países. Los líderes de crecimiento que incorporaron IA en flujos comerciales reportaron beneficios en eficiencia del vendedor y experiencia del cliente; la publicación subraya que pocas organizaciones han escalado IA en una función completa. [McKinsey: The future of B2B sales](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/the-future-of-b2b-sales-how-growth-champions-rewire-their-playbooks-with-ai)
- Gartner informó en febrero de 2026 que el 91% de los líderes de servicio encuestados sentía presión ejecutiva para implementar IA; el estudio también describe cambios previstos en las funciones y habilidades de los equipos de atención. Es una encuesta de líderes, no una medición de éxito de todos los despliegues. [Gartner: 2026 customer service and support leaders](https://www.gartner.com/en/newsroom/press-releases/2026-02-18-gartner-survey-finds-ninety-one-percent-of-customer-service-leaders-under-pressure-to-implement-ai-in-2026)

**Lectura profesional:** hay mucho interés y numerosos pilotos, pero la adopción no equivale a rentabilidad. La pregunta central es qué proceso mejora y qué evidencia demuestra esa mejora.

---

## 2. Mapa de modelos: quién desarrolla la inteligencia

El mercado tiene proveedores globales y chinos, modelos propietarios, modelos de pesos abiertos, modelos especializados y plataformas de inferencia. La elección debe hacerse por tarea, no por nacionalidad o popularidad.

### 2.1. Familias internacionales de modelos

| Empresa o ecosistema | Familias conocidas | Capacidades a evaluar en desarrollo comercial |
|---|---|---|
| OpenAI | GPT y modelos multimodales | Investigación, razonamiento, análisis, voz, generación y uso de herramientas |
| Anthropic | Claude | Análisis documental, redacción, código y trabajo con herramientas |
| Google DeepMind | Gemini | Multimodalidad, búsqueda, productividad, razonamiento y ecosistema Google |
| Microsoft | Modelos de Microsoft y acceso a modelos asociados | Copilotos, integración empresarial y flujos con Dynamics |
| Amazon | Nova y servicios de Bedrock | Construcción de aplicaciones empresariales y modelos gestionados |
| Mistral AI | Modelos Mistral | Despliegues empresariales, modelos eficientes y opciones de infraestructura |
| Cohere | Command y modelos de representación | Búsqueda empresarial, RAG y recuperación de conocimiento |
| xAI | Grok | Asistencia general y análisis de información disponible en sus productos |

La lista es orientativa. No es una clasificación de calidad ni un aval de disponibilidad en Perú. Las versiones, condiciones de API, licencias, privacidad, precios y funciones deben comprobarse en la documentación vigente de cada proveedor.

### 2.2. Familias chinas que conviene estudiar

| Empresa | Familia o aplicación | Interés comercial |
|---|---|---|
| Alibaba | Qwen, Qwen App, QwenWork, Wukong | Comercio conversacional, operaciones de tiendas y agentes empresariales |
| DeepSeek | DeepSeek | Razonamiento, programación, análisis y modelos con opciones de pesos abiertos |
| ByteDance | Doubao, Doubao Work, Seed, Dreamina/Jimeng, Douyin, Ocean Engine | Asistencia, contenido, publicidad, video y comercio social |
| Baidu | ERNIE, Qianfan, Digital Employee, agentes de marketing | Captación de leads, marketing de búsqueda y humanos digitales |
| Tencent | Hunyuan/Hy, WeLM, Yuanbao, Xiaowei, WorkBuddy, CodeBuddy | Ecosistema social, mini tiendas, publicidad y productividad |
| Z.ai / Zhipu | GLM | Modelos generales, código y agentes |
| Moonshot AI | Kimi | Lectura extensa, investigación y trabajo con documentos |
| MiniMax | Modelos MiniMax, Hailuo | Voz, conversación y generación audiovisual |
| Kuaishou | Kling, Vanchin y sistemas de recomendación | Video, contenido comercial y publicidad |

**No confundir:** Qwen es una familia de modelos; Qwen App es una aplicación; QwenWork es una plataforma de trabajo; Wukong es una plataforma empresarial de agentes. La misma distinción se debe aplicar a los demás ecosistemas.

---

## 3. Productos y movimientos internacionales relevantes

### 3.1. OpenAI: ChatGPT para trabajo comercial y presencia de empresas

En noviembre de 2026 OpenAI presentó ChatGPT for Sales, con flujos para investigar cuentas, preparar reuniones, reunir contexto del CRM, preparar propuestas y dar seguimiento. La publicación describe conexiones con herramientas como Salesforce, HubSpot, Apollo, Clay, Gong, DocuSign y otras integraciones. La disponibilidad de funciones y conectores varía según plan, región y configuración. [OpenAI: Introducing ChatGPT for Sales](https://openai.com/index/introducing-chatgpt-for-sales/)

También presentó Businesses in ChatGPT y Business Agents en beta. Las empresas elegibles pueden reclamar su perfil, mantener información y feeds de productos actualizados y ofrecer un agente para responder preguntas sobre sus productos o servicios. La actualización del 19 de noviembre de 2026 indicó que negocios de e-commerce y servicios en línea fuera de Estados Unidos podían ser elegibles para reclamar su negocio y publicar agentes; esto no significa que todas las categorías o funciones estén disponibles para cualquier empresa peruana. [OpenAI: Introducing Businesses in ChatGPT](https://openai.com/index/introducing-businesses-chatgpt/)

**Qué enseña:** la marca debe cuidar cómo aparece en respuestas de IA, mantener datos comerciales exactos y conectar la información del negocio con canales donde el usuario investiga.

### 3.2. Google: Gemini, AI Mode y Universal Commerce Protocol

Google impulsa experiencias de búsqueda y compra asistidas por IA. En marzo de 2026 comunicó nuevas capacidades de Universal Commerce Protocol (UCP), entre ellas funciones para carrito, consulta de catálogo e identidad del comprador, de modo que agentes y comercios puedan intercambiar información estructurada. [Google: UCP updates](https://blog.google/products-and-platforms/products/shopping/ucp-updates/)

**Qué enseña:** el catálogo debe tener atributos claros, precio, disponibilidad, variantes, condiciones, identidad del vendedor y datos actualizados. No basta con una descripción creativa.

### 3.3. Salesforce: Agentforce y comercio agéntico

Salesforce anunció en julio de 2026 agentes para compradores, vendedores y comerciantes, conectando experiencias B2C, B2B, punto de venta y gestión de pedidos. Las cifras de resultados comerciales comunicadas por Salesforce se deben tratar como datos de la propia empresa y revisar su metodología antes de utilizarlas como referencia de retorno. [Salesforce: Agentforce Commerce](https://www.salesforce.com/ap/news/press-releases/2026/07/06/as-ai-agents-transform-commerce-salesforce-unleashes-its-biggest-agentforce-commerce-release-yet/)

**Qué enseña:** el agente necesita contexto del cliente, catálogo, reglas comerciales, inventario y capacidades transaccionales; una conversación aislada no constituye un sistema de comercio.

### 3.4. HubSpot: Breeze y Marketing Studio

HubSpot presentó en septiembre de 2026 mejoras en Breeze Assistant y Marketing Studio, con agentes para ayudar a identificar problemas de campañas, planificar acciones, crear contenido y personalizar secuencias desde el contexto del CRM. Las cifras de mejora publicadas por HubSpot corresponden a sus primeros clientes y son resultados reportados por el proveedor. [HubSpot: Fall 2026 Spotlight](https://www.hubspot.com/company-news/fall-26-spotlight)

**Qué enseña:** el marketing automatizado funciona mejor cuando la IA tiene contexto de contactos, campañas, etapas de compra y resultados; producir más contenido sin estrategia puede aumentar ruido.

### 3.5. Microsoft: Dynamics 365, Copilot Studio y Agent 365

El 9 de diciembre de 2026 Microsoft describió nuevos agentes para ventas, servicio, finanzas y operaciones. Su Sales Development Agent, en vista previa pública según la publicación, investiga, califica e interactúa con leads. Microsoft también presentó Agent 365 como capa para supervisar, gobernar y controlar agentes, y Copilot Studio para combinar IA con flujos deterministas y aprobaciones. [Microsoft: next wave of agentic business processes](https://www.microsoft.com/en-us/dynamics-365/blog/business-leader/2026/12/09/delivering-the-next-wave-of-agentic-business-processes-in-dynamics-365/)

**Qué enseña:** una empresa necesita gestionar los agentes como parte de su infraestructura, con permisos, costos, registros, responsables y límites.

### 3.6. Protocolos y estándares: el comercio necesita hablar un idioma común

Google presentó UCP como estándar abierto para conectar experiencias de compra, empresas y proveedores de pago. El ecosistema también discute protocolos como MCP y A2A para conectar agentes con herramientas y otros agentes. No son sinónimos:

- MCP ayuda a conectar aplicaciones de IA con herramientas y fuentes de contexto.
- A2A permite comunicación e interoperabilidad entre agentes.
- UCP estructura capacidades del comercio, como descubrimiento de productos, carrito y checkout.
- AP2 aborda aspectos de pagos agénticos.
- APIs tradicionales siguen siendo esenciales para conectar sistemas.

Fuentes: [Google Developers: Under the Hood — UCP](https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/) y [W3C: Workshop on E-Commerce for Humans and AI Agents](https://www.w3.org/2026/ecommerce-agents/report.html).

---

## 4. China: por qué es un laboratorio mundial de comercio con IA

China merece un estudio especial porque combina modelos propios, plataformas de contenido, pagos, comercio electrónico, logística, redes sociales, fabricantes y servicios locales dentro de ecosistemas integrados.

En muchos casos, el consumidor puede descubrir un producto, conversar con un asistente, comparar alternativas, pagar y gestionar la entrega dentro de una misma red de servicios. Esa integración reduce fricciones que otros mercados deben resolver mediante múltiples proveedores.

### 4.1. El ecosistema comercial integrado

~~~mermaid
flowchart TD
 A[Modelo fundacional] --> B[Asistente conversacional]
 B --> C[Contenido y descubrimiento]
 C --> D[Catálogo y recomendación]
 D --> E[Agente de compra]
 E --> F[Pago]
 F --> G[Logística]
 G --> H[Postventa y fidelización]
 I[Datos y contexto] --> B
 I --> D
 I --> H
 J[Publicidad y medición] --> C
 J --> D
~~~

### 4.2. Alibaba: Qwen, Taobao, Tmall y Wukong

Alibaba conectó Qwen con el catálogo de Taobao y Tmall, permitiendo explorar, comparar, realizar pedidos y gestionar entregas mediante conversación. La empresa informó que la integración cubría más de cuatro mil millones de productos y que los agentes incluían habilidades para pedidos, logística y postventa. Es una descripción del proveedor, no una auditoría independiente de todas las transacciones. [Alibaba: Qwen y Taobao, mayo de 2026](https://home.alibabagroup.com/en-US/document-1991231293551017984)

Wukong fue presentado como plataforma empresarial capaz de coordinar agentes y trabajar con navegador, computadora y sistemas en la nube. Alibaba describe integraciones progresivas con Taobao, Tmall, 1688, Alipay y Alibaba Cloud, y soluciones para sectores como e-commerce y comercio transfronterizo. Su anuncio inicial indicaba una beta por invitación. [Alibaba: Wukong, marzo de 2026](https://www.alibabagroup.com/en-US/document-1971078136456019968)

En octubre de 2026 Alibaba Cloud presentó QwenWork E-Commerce en beta por invitación en China. Según el proveedor, puede consolidar ventas, inventario y gasto publicitario de varias tiendas, proponer planes de producto, publicidad y transmisiones en vivo, identificar tendencias y generar en lote imágenes y textos comerciales. [Alibaba Cloud: QwenWork E-Commerce](https://www.alibabacloud.com/blog/qwenwork-unveiled-e-commerce-tool-to-help-merchants-in-china-boost-efficiency_603637)

**Aprendizaje:** la IA no se limita a escribir anuncios; puede convertirse en el centro operativo de una tienda: análisis, merchandising, contenidos, campañas, inventario, atención y postventa.

### 4.3. ByteDance: Doubao, Douyin y Ocean Engine

ByteDance presenta Doubao como asistente de IA para el mercado chino, Doubao Work como producto orientado a tareas complejas, Douyin E-commerce como ecosistema de comercio mediante videos y transmisiones en vivo, y Ocean Engine como plataforma de marketing digital. [ByteDance: Products and Services](https://www.bytedance.com/products-services?locale=en)

**Aprendizaje:** la conexión entre contenido, recomendación, publicidad, creadores, interacción y compra permite convertir entretenimiento en descubrimiento comercial. La IA puede ayudar a analizar tendencias, generar piezas audiovisuales, personalizar mensajes y optimizar distribución.

No asumir que Doubao, Douyin u Ocean Engine están disponibles con las mismas funciones fuera de China. La estrategia debe estudiar el mecanismo, no copiar una plataforma sin revisar mercado, idioma, pagos, regulación y distribución local.

### 4.4. Baidu: búsqueda, marketing y agentes de captación

Baidu describe servicios de marketing nativos de IA que incluyen agentes y humanos digitales. Sus agentes pueden utilizar conversaciones de varias rondas para aclarar la intención de usuarios y encontrar leads más relevantes. La empresa también describe transmisiones en vivo con humanos digitales y una plataforma de marketing que integra compra de medios y funciones de CRM. [Baidu: General Business](https://ir.baidu.com/baidu-general-business/)

**Aprendizaje:** un anuncio puede convertirse en una conversación de diagnóstico. El agente hace preguntas para determinar si existe encaje y entrega un lead mejor contextualizado al equipo comercial.

### 4.5. Tencent: Weixin, Mini Shops, Xiaowei y publicidad

Tencent describe la integración de IA en búsqueda, recomendaciones, servicio al cliente y contenido dentro de Weixin. También informó que Xiaowei se encontraba en una prueba de prototipo a pequeña escala como agente contextual dentro de Weixin. Su ecosistema conecta cuentas oficiales, videos, mini programas, mini tiendas y pagos. [Tencent: documento corporativo 2026](https://www.tencent.com/wp-content/uploads/2026/10/c700_Joshua-PS-Publication-Announcement.pdf)

**Aprendizaje:** el canal social puede ser también canal de atención, catálogo, recomendación, fidelización y transacción. La integración es tan importante como el modelo.

### 4.6. JD.com: recomendación, avatares, logística y atención

En su campaña Singles' Day de 2026, JD describió asistentes de compra, recomendaciones y pedidos mediante conversación, avatares de IA para transmisiones comerciales y modelos aplicados a logística. La empresa informó de más de 20,000 avatares en transmisiones durante la campaña. Son cifras publicadas por la compañía y no deben tomarse como una comparación independiente de rentabilidad. [JD.com: Singles' Day 2026](https://jdcorporateblog.com/jd-coms-2026-singles-day-grand-promotion-ai-services-and-omnichannel-retail/)

**Aprendizaje:** la IA puede operar tanto en la cara visible del comercio —venta y contenido— como en la parte invisible: previsión de demanda, inventario, asignación de capacidad y entrega.

### 4.7. Meituan: delegación de tareas cotidianas

Harvard Business Review analizó el caso del agente Xiaomei de Meituan y la transición de chatbot a sistema que interpreta una necesidad, aplica preferencias y ejecuta tareas dentro del ecosistema de servicios. [HBR: What China’s AI Agents Reveal About the Future of Commerce](https://hbr.org/2026/04/research-what-chinas-ai-agents-reveal-about-the-future-of-commerce)

**Aprendizaje:** el usuario no siempre quiere una lista de opciones; a veces quiere delegar una tarea completa, con condiciones claras y confirmación.

### 4.8. Kuaishou: video generativo y sistemas comerciales

Kuaishou comunicó en sus resultados del tercer trimestre de 2026 avances de Kling en generación de video y el uso de IA en publicidad y e-commerce, incluyendo recomendación generativa, creación de contenido, pujas inteligentes y agentes para modelos de recomendación. [Kuaishou: Q3 2026 results](https://ir.kuaishou.com/news-releases/news-release-details/kuaishou-technology-announces-third-quarter-2026-unaudited/)

**Aprendizaje:** el contenido generativo empieza a conectarse con sistemas de distribución y optimización publicitaria, no solo con la producción creativa.

### 4.9. Política industrial y comercial china

En octubre de 2026, el gobierno chino publicó medidas para impulsar IA en diseño, producción, marketing, distribución, logística, asistencia de compra y experiencias de compra virtuales. [Gobierno de China / Xinhua: medidas para innovación tecnológica en comercio](https://english.www.gov.cn/news/202610/19/content_WS6ad5dd29c6d00ca5f9a0dcad.html)

Esto ayuda a entender que el avance chino no depende solamente de aplicaciones individuales: existe una estrategia más amplia de adopción en comercio, servicios y distribución.

---

## 5. Comparación: qué observar en China y qué observar en Occidente

| Dimensión | Ecosistemas chinos estudiados | Plataformas globales y occidentales estudiadas |
|---|---|---|
| Distribución | Superapps, video, comercio y servicios integrados | Búsqueda, CRM, apps, marketplaces y canales propios |
| Compra | Conversación conectada a catálogo, pago y logística en ciertos ecosistemas | Integraciones, feeds, protocolos y agentes de comercio en expansión |
| Marketing | Contenido, recomendación, live commerce y performance | CRM, campañas multicanal, automatización y agentes |
| Operación | Agentes conectados a tiendas, inventario y ecosistemas | Agentes empresariales conectados a CRM, ERP y aplicaciones |
| Datos | Ecosistemas con señales de contenido y transacción | Integraciones empresariales y feeds de producto |
| Reto | Interoperabilidad externa, regulación y dependencia de ecosistemas | Conectar plataformas, datos y protocolos heterogéneos |

No existe una única fórmula superior para todos los mercados. La estructura de pagos, privacidad, hábitos, regulación y distribución modifica la viabilidad de cada modelo.

---

## 6. GEO y AEO: cómo preparar una marca para ser encontrada por asistentes de IA

El SEO tradicional busca mejorar la visibilidad en buscadores. GEO (Generative Engine Optimization) y AEO (Answer Engine Optimization) se utilizan para describir prácticas que ayudan a que una marca, producto o fuente sea comprendida y considerada por sistemas que generan respuestas.

Son disciplinas en evolución: no existe una fórmula garantizada para aparecer en todas las respuestas de IA.

### 6.1. Qué debe tener una ficha de producto legible por personas y agentes

| Campo | Ejemplo de información |
|---|---|
| Identidad | Marca, modelo, SKU o identificador |
| Descripción | Qué es y para quién sirve |
| Atributos | Tamaño, material, capacidad, compatibilidad |
| Precio | Importe, moneda, impuestos y vigencia |
| Disponibilidad | Stock, variantes y plazo |
| Entrega | Zonas, costo y condiciones |
| Garantía | Cobertura, exclusiones y duración |
| Devolución | Política clara y accesible |
| Evidencia | Manuales, certificaciones y reseñas verificables |
| Vendedor | Razón social, contacto y canales oficiales |

### 6.2. Flujo de preparación para GEO

~~~mermaid
flowchart TD
 A[Auditar sitio y catálogo] --> B[Corregir datos y atributos]
 B --> C[Publicar contenido útil y verificable]
 C --> D[Implementar datos estructurados]
 D --> E[Actualizar feeds y disponibilidad]
 E --> F[Monitorear consultas en asistentes]
 F --> G[Medir menciones, clics y conversiones]
 G --> H[Mejorar información]
 H --> B
~~~

### 6.3. Prueba de visibilidad en asistentes

Crear 30 preguntas reales que un comprador formularía, por ejemplo:
- ¿Qué proveedor ofrece este servicio en mi ciudad?
- ¿Qué diferencia hay entre estas dos opciones?
- ¿Qué solución funciona con este equipo?
- ¿Cuál tiene garantía y entrega más rápida?
- ¿Qué opción se ajusta a este presupuesto?

Probarlas en varios asistentes, registrar si la marca aparece, qué atributos se mencionan, qué errores aparecen y si la respuesta enlaza a fuentes confiables. Repetir periódicamente con el mismo método.

**No manipular reseñas, inventar autoridad ni crear páginas repetitivas para engañar a sistemas de búsqueda.** La mejor base es información útil, exacta, consistente y comprobable.

---

## 7. Tendencias y señales que conviene vigilar en 2027

Estas son líneas de desarrollo observables, no predicciones garantizadas:

1. **Agentes con capacidad transaccional:** pasar de recomendar a ejecutar tareas autorizadas.
2. **Comercio conversacional:** descubrir, comparar y comprar mediante lenguaje natural.
3. **Publicidad generativa y optimización automática:** combinar creatividades, audiencias y reglas de inversión.
4. **Agentes especializados por función:** prospección, atención, analítica, inventario, cotización y postventa.
5. **Contenido audiovisual a escala:** videos, demostraciones, traducción, doblaje y adaptación por segmento.
6. **Modelos pequeños y especializados:** reducir costo y latencia para tareas repetitivas.
7. **Gobierno de agentes:** controlar identidades, permisos, acciones, costos y auditoría.
8. **Interoperabilidad:** protocolos para que agentes, comercios y pagos se comuniquen.
9. **Datos de producto y negocio:** catálogos, precios, inventario y políticas legibles por máquinas.
10. **Experiencias híbridas:** agentes que resuelven lo rutinario y personas que atienden lo complejo.

### Preguntas para analizar una novedad

- ¿Es una demostración, un piloto, una beta o un producto disponible?
- ¿Quién lo lanzó y en qué mercado?
- ¿Qué problema comercial resuelve?
- ¿Qué datos y permisos necesita?
- ¿Qué puede ejecutar realmente?
- ¿Qué resultados reporta el proveedor?
- ¿Hay validación independiente?
- ¿Cuál es el costo total?
- ¿Qué riesgo crea?
- ¿Qué aprendizaje se puede adaptar a Latinoamérica?

---

## 8. Bibliografía y fuentes primarias del panorama mundial

### Investigación y análisis
- [McKinsey — The future of B2B sales: How growth champions rewire their playbooks with AI (16 julio 2026)](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/the-future-of-b2b-sales-how-growth-champions-rewire-their-playbooks-with-ai)
- [McKinsey — Who wins when AI does the shopping? (28 octubre 2026)](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/who-wins-when-ai-does-the-shopping-new-evidence-on-agentic-commerce)
- [Gartner — Customer service and support leaders' goals for 2026 (18 febrero 2026)](https://www.gartner.com/en/newsroom/press-releases/2026-02-18-gartner-survey-finds-ninety-one-percent-of-customer-service-leaders-under-pressure-to-implement-ai-in-2026)
- [Harvard Business Review — What China’s AI Agents Reveal About the Future of Commerce (17 abril 2026)](https://hbr.org/2026/04/research-what-chinas-ai-agents-reveal-about-the-future-of-commerce)

### Empresas y productos
- [OpenAI — ChatGPT for Sales (17 noviembre 2026)](https://openai.com/index/introducing-chatgpt-for-sales/)
- [OpenAI — Businesses in ChatGPT (10 noviembre 2026; actualización 19 noviembre)](https://openai.com/index/introducing-businesses-chatgpt/)
- [Google — Universal Commerce Protocol updates (19 marzo 2026)](https://blog.google/products-and-platforms/products/shopping/ucp-updates/)
- [Salesforce — Agentforce Commerce (6 julio 2026)](https://www.salesforce.com/ap/news/press-releases/2026/07/06/as-ai-agents-transform-commerce-salesforce-unleashes-its-biggest-agentforce-commerce-release-yet/)
- [HubSpot — Fall 2026 Spotlight (16 septiembre 2026)](https://www.hubspot.com/company-news/fall-26-spotlight)
- [Microsoft — Agentic business processes in Dynamics 365 (9 diciembre 2026)](https://www.microsoft.com/en-us/dynamics-365/blog/business-leader/2026/12/09/delivering-the-next-wave-of-agentic-business-processes-in-dynamics-365/)

### China
- [Alibaba — Qwen y Taobao (11 mayo 2026)](https://home.alibabagroup.com/en-US/document-1991231293551017984)
- [Alibaba — Wukong (17 marzo 2026)](https://www.alibabagroup.com/en-US/document-1971078136456019968)
- [Alibaba Cloud — QwenWork E-Commerce (14 octubre 2026)](https://www.alibabacloud.com/blog/qwenwork-unveiled-e-commerce-tool-to-help-merchants-in-china-boost-efficiency_603637)
- [ByteDance — Products and Services](https://www.bytedance.com/products-services?locale=en)
- [Baidu — General Business](https://ir.baidu.com/baidu-general-business/)
- [Tencent — Corporate document 2026](https://www.tencent.com/wp-content/uploads/2026/10/c700_Joshua-PS-Publication-Announcement.pdf)
- [JD.com — Singles’ Day 2026](https://jdcorporateblog.com/jd-coms-2026-singles-day-grand-promotion-ai-services-and-omnichannel-retail/)
- [Kuaishou — Q3 2026 results](https://ir.kuaishou.com/news-releases/news-release-details/kuaishou-technology-announces-third-quarter-2026-unaudited/)
- [Gobierno de China / Xinhua — Technology-driven innovation in commerce (19 octubre 2026)](https://english.www.gov.cn/news/202610/19/content_WS6ad5dd29c6d00ca5f9a0dcad.html)

### Estándares
- [Google Developers — Universal Commerce Protocol](https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/)
- [Google Developers — Guide to AI Agent Protocols](https://developers.googleblog.com/developers-guide-to-ai-agent-protocols/)
- [W3C — E-Commerce for Humans and AI Agents workshop (2026)](https://www.w3.org/2026/ecommerce-agents/report.html)

**Nota metodológica:** los anuncios de proveedores sirven para conocer capacidades y disponibilidad declarada. Las cifras de resultados de cada compañía deben identificarse como datos reportados por ella, salvo que exista evaluación independiente. Las funciones en beta, piloto o prueba limitada no se presentan como disponibilidad general.

[Volver al volumen 14](./14-inteligencia-artificial-automatizacion-comercial.md) · [Volver a la biblioteca avanzada](./README.md)

## Actualización puntual: Doubao Shopping y el comercio conversacional en China

A finales de noviembre de 2026, medios tecnológicos chinos informaron que ByteDance estaba probando en un grupo limitado de usuarios una entrada independiente de «Doubao Shopping» dentro de la aplicación Doubao, conectada con el ecosistema de comercio de Douyin. Los reportes describen comparación de productos, fichas, ofertas y acceso a la experiencia de tienda. La función se encontraba en prueba limitada; no debe presentarse como lanzamiento general ni como agente autónomo que complete todas las operaciones sin intervención. Un análisis práctico de 36Kr observó límites de continuidad de contexto entre pantallas y señaló que ciertas acciones de compra seguían requiriendo intervención del usuario. [36Kr, noviembre de 2026](https://eu.36kr.com/en/p/4096118265288328) · [Ebrun, 25 noviembre 2026](https://english.ebrun.com/20261125/722997.shtml)

**Por qué importa:** el avance no es solo que la IA recomiende productos. La plataforma intenta convertir la conversación en una puerta de entrada al catálogo, contenido, promociones y operaciones de comercio ya existentes.

**Qué debe investigarse:** continuidad de contexto, calidad de recomendaciones, transparencia de publicidad, atribución de ventas, permisos de compra y experiencia al pasar de conversación a transacción.
