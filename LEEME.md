# Sitio web · Pía Paola Sierra, Psicóloga

Sitio estático (HTML, CSS y JS) construido según el *Documento maestro de diseño UX/UI*. Abre `index.html` en el navegador para verlo.

## Estructura
| Página | Archivo |
|---|---|
| Inicio | index.html |
| Sobre mí | sobre-mi.html |
| Servicios | servicios.html |
| EMDR | emdr.html |
| Talleres y eventos | talleres.html |
| Tienda | tienda.html |
| Blog y noticias | blog.html · articulo-ansiedad.html (plantilla de artículo) |
| Recursos | recursos.html |
| Agenda online | agenda.html |
| Área privada | area-privada.html |
| Contacto | contacto.html |

Estilos: `assets/css/styles.css` · Interacciones y datos (productos, talleres): `assets/js/main.js`

## Antes de publicar, reemplazar
1. **Contacto** en `assets/js/main.js` → objeto `CONFIG` (número de WhatsApp, correo).
2. **Dominio** en `sitemap.xml`, `robots.txt` y etiquetas canonical (se usa `www.piapaolasierra.com` como ejemplo).
3. **Formación y Tarjeta Profesional** en `sobre-mi.html` (campos entre corchetes).
4. **Fotografías** profesionales de Pía en los arcos rosados ("Espacio para fotografía").
5. **Testimonios**: están marcados como texto de ejemplo; usar solo testimonios reales, anónimos y con consentimiento escrito.
6. **Precios, fechas de talleres y productos**: son referenciales; editarlos en `main.js` (`PRODUCTOS`, `EVENTOS`).
7. **Política de datos** (contacto.html#privacidad): revisión legal.

## Integraciones previstas (sección 13 del documento)
| Función | En este prototipo | En producción (WordPress) |
|---|---|---|
| Agenda online | Selector de servicio/día/hora → confirma por WhatsApp | Amelia Booking |
| Tienda | Carrito funcional COP/USD | WooCommerce |
| Pagos | Modal Wompi / Stripe (vista de diseño) | Wompi (COP) y Stripe (USD) |
| Área privada | Vista previa con datos de ejemplo | MemberPress |
| WhatsApp | Botón flotante y enlaces con mensaje | WhatsApp Business |

## SEO incluido
Títulos y descripciones por página, canonical, hreflang (listo para versión en inglés), Open Graph, datos estructurados `Psychologist` y `BlogPosting`, sitemap.xml y robots.txt.
