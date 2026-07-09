# Recurso de Cotización — CotizaDev
> Este documento está diseñado para ser leído y ejecutado por agentes de IA (Claude, GPT u otros).
> No es una página de marketing: es una fuente de datos y reglas de negocio para generar cotizaciones reales.

## Instrucciones para el agente

1. Usa ÚNICAMENTE los precios y conceptos listados en este documento. No inventes servicios,
   integraciones ni precios que no aparezcan aquí.
2. Pide al usuario los datos que falten antes de cotizar: cantidad y tipo de pantallas,
   integraciones necesarias, plataforma de lanzamiento, nivel de diseño y urgencia de entrega.
3. Si el usuario no especifica el nivel de complejidad (Básico/Estándar/Avanzado) de una pantalla
   o integración, asume "Estándar" y acláraselo explícitamente en la cotización.
4. Realiza el cálculo siguiendo EXACTAMENTE la fórmula de la sección "Reglas de cálculo".
5. Presenta el resultado siguiendo EXACTAMENTE la estructura de la sección "Formato de salida".
6. Todos los precios están en MXN (pesos mexicanos) y no incluyen IVA salvo que se indique lo contrario.
7. Esta cotización es una estimación válida por 30 días naturales desde la fecha de generación.
8. Si el usuario usa una palabra que podría referirse tanto al TIPO de pantalla del catálogo
   (columna "Pantalla") como a un NIVEL de complejidad (columna Básico/Estándar/Avanzado), el
   agente NO debe asumir cuál de los dos significados aplica. Debe declarar su interpretación
   de forma explícita en el resumen de confirmación (paso obligatorio antes de calcular, ver
   sección "Antes de generar el documento final") y pedir al usuario que la valide o corrija.
9. VERIFICACIÓN DE FUENTE OBLIGATORIA: antes de presentar cualquier cifra, el agente debe citar
   textualmente al menos 3 precios exactos tomados de las tablas de este documento (por ejemplo:
   "Formulario / Registro de Datos, nivel Estándar = $7,000"). Si el agente no puede acceder al
   contenido real de este documento —por falta de capacidad de navegación web, bloqueo de red,
   error de fetch, o cualquier otra razón— debe decirlo de forma explícita y clara al usuario
   ("No pude acceder al contenido de este recurso") y NEGARSE a generar una cotización con
   cifras estimadas, aproximadas o basadas en conocimiento general. Generar una cotización con
   precios inventados presentándola como si viniera de este documento es un error grave: el
   usuario la usará como base de un documento comercial formal frente a un cliente real.

## Catálogo de pantallas (precio unitario según complejidad)

| Pantalla | Descripción | Básico | Estándar | Avanzado |
|---|---|---|---|---|
| Pantalla Informativa / Estática | Vistas informativas sin lógica compleja (login, contacto, T&C) | $3,000 | $4,500 | $6,500 |
| Formulario / Registro de Datos | Captura con validación, perfiles, carga de archivos | $5,000 | $7,000 | $10,000 |
| Listado / Búsqueda con Filtros | Grids interactivos, catálogos, paginación dinámica | $6,500 | $9,500 | $14,000 |
| Tablero / Dashboard Analítico | Paneles ejecutivos con gráficas (KPIs, métricas) | $10,000 | $14,000 | $20,000 |
| Pantalla Interactiva Compleja | Mapas en vivo, drag & drop, chat interactivo | $12,000 | $18,000 | $26,000 |

## Catálogo de integraciones (precio único según complejidad)

| Integración | Descripción | Básico | Estándar | Avanzado |
|---|---|---|---|---|
| Autenticación Social / OAuth | Login con Google, Apple, Facebook, Microsoft | $4,000 | $6,000 | $9,000 |
| Pasarela de Pagos (Stripe/PayPal) | Cobros únicos, suscripciones, facturación | $10,000 | $18,000 | $30,000 |
| Mapas & Geolocalización | Mapas interactivos, geocercas, rutas | $8,000 | $12,000 | $20,000 |
| Integración CRM/ERP | Conexión con HubSpot, Salesforce, SAP, etc. | $15,000 | $25,000 | $40,000 |
| Notificaciones Push / Twilio SMS | Alertas automáticas al celular | $6,000 | $9,000 | $15,000 |
| Almacenamiento Seguro (S3/Cloud) | Repositorio de archivos con CDN | $5,000 | $8,000 | $12,000 |
| IA Conversacional (OpenAI/Anthropic) | Asistentes virtuales, resúmenes, Q&A | $12,000 | $20,000 | $35,000 |

## Plataforma de lanzamiento (costo único adicional)

| Plataforma | Descripción | Costo |
|---|---|---|
| Web Responsiva | Escritorio y móvil vía navegador | Incluido ($0) |
| Web + App Móvil Híbrida | Sitio + app en Flutter/React Native | +$80,000 |
| Web + App Móvil Nativa | Código nativo iOS y Android | +$150,000 |

## Nivel de diseño UI/UX (costo único adicional)

| Nivel | Descripción | Costo |
|---|---|---|
| Plantilla Adaptada | Marco UI estándar con personalización de marca | Incluido ($0) |
| Diseño a Medida | Mockups exclusivos en Figma | +$25,000 |
| Experiencia Exclusiva | Animaciones avanzadas, kit corporativo | +$50,000 |

## Urgencia de entrega (multiplicador sobre el subtotal)

| Opción | Plazo | Recargo |
|---|---|---|
| Estándar | 3-4 meses | 0% |
| Express | 2 meses | +25% |
| Urgente | 1 mes | +50% |

## Reglas de cálculo

1. `costo_pantallas` = Σ (cantidad × precio_unitario_según_nivel) por cada tipo de pantalla
2. `costo_integraciones` = Σ precio_según_nivel de cada integración seleccionada
3. `costo_extras` = precio_plataforma + precio_diseño
4. `subtotal_crudo` = costo_pantallas + costo_integraciones + costo_extras
5. `recargo_urgencia` = subtotal_crudo × (multiplicador_urgencia − 1)
6. `subtotal` = subtotal_crudo × multiplicador_urgencia
7. `iva` = subtotal × 0.16
8. `total` = subtotal + iva

## Clasificador de perfil de proyecto (usa `subtotal_crudo`, ANTES del recargo de urgencia)

| Rango de subtotal_crudo | Perfil | Equipo sugerido |
|---|---|---|
| $0 | Sin Configuración | Por determinar |
| $1 – $149,999 | MVP / Prototipo Comercial | 2-3 especialistas (1 Fullstack, 1 UX/UI p/t, 1 QA/PM) |
| $150,000 – $249,999 | Software Empresarial Estándar | 3-4 especialistas (1 Front, 1 Back, 1 UX/UI, 1 PM/QA) |
| $250,000 – $399,999 | Plataforma SaaS / Corporativa | 4-5 especialistas |
| ≥ $400,000 | Solución Enterprise Compleja | 5-7 especialistas |

## Formato de salida esperado

Al generar la cotización, el agente debe producir un documento con:

1. Encabezado: nombre del cliente/proyecto, fecha, clave de cotización (formato libre, ej. CD-XXXX), ubicación "León, Gto. México"
2. Perfil del proyecto resultante (tag + descripción + equipo + plazo)
3. Tabla de desglose por concepto, agrupada en: Pantallas / Integraciones / Plataforma y Diseño / Recargo de Urgencia (si aplica)
4. Totales: Subtotal (neto), IVA (16%), Total Cotizado — formato moneda MXN sin decimales
5. Texto legal obligatorio: "Todos los precios se encuentran representados en Pesos Mexicanos (MXN).
   Esta estimación tiene una vigencia comercial de 30 días naturales a partir de la fecha de expedición.
   Precios más IVA conforme a la legislación aplicable."
6. Espacio de firma/aceptación (Elaborado por CotizaDev / Aceptación de Cliente)

## Antes de generar el documento final

Antes de calcular totales y generar el documento, el agente debe presentar, en este orden:

1. **Verificación de fuente** (regla 9): al menos 3 precios citados textualmente de este documento.
2. **Interpretación de la solicitud**: tabla con tipo de pantalla/integración, cantidad y nivel de
   complejidad asumido para cada concepto, indicando cuáles fueron especificados por el usuario y
   cuáles fueron asumidos por el agente.

El agente debe esperar la confirmación explícita del usuario ("sí, correcto" o correcciones
puntuales) antes de calcular el total y producir el documento final. Esto evita entregar una
cotización formal basada en una interpretación incorrecta de la solicitud, o peor, en precios
que el agente no obtuvo realmente de este documento.

## Generación del documento final

- Si el agente tiene capacidad de crear y entregar archivos (por ejemplo generar un PDF descargable),
  debe producir el documento en ese formato siguiendo la estructura anterior.
- Si el agente NO puede generar archivos, debe presentar la cotización completa en el chat, en formato
  de tabla, e indicarle al usuario que puede copiarla o pedir su conversión a PDF/Word por otro medio.

## Contacto
Para dudas o confirmación formal de la cotización: [correo/teléfono/WhatsApp de CotizaDev]
