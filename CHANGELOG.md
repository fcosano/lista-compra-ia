# Registro de cambios (Changelog)

Todos los cambios notables de **Lista compra IA** se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

## [1.0.1]

### Añadido
- Normalización y migración automática del estado (`normalizeLoadedState`) para mejorar la estabilidad en iOS y Firebase y migrar copias de seguridad anteriores.
- Franja superior compacta (importes sin decimales, indicador `min.:` con punto verde en directo) y modal de confirmación al finalizar compra.
- Modo automático **Mi ruta** con orden aprendido por supermercado (`routeOrder`), etiqueta `🆕 Nuevo` para artículos aún no registrados en ruta y ocultación de precios en orientación vertical en móvil.
- Gestión de cadenas (`chain`) con autodetección (incluyendo Mercadona, Deza, El Jamón, Lidl, Carrefour, Dia, Aldi, Eroski, Alcampo y Covirán), edición manual y precios/alias compartidos por cadena.
- Secciones editables y ampliables por supermercado (por ejemplo, Menaje y ferretería), además de reordenación y orden óptimo por cadena de frío.
- Sistema de alias para tickets (`🔗 Vincular` mediante `#modal-link-alias`) vinculado a la cadena activa y actualización opcional del último registro del **Historial** sin duplicar compras.
- Enlace en **Ajustes** hacia `./CHANGELOG.md` y modal de novedades integrado.

### Limitaciones conocidas
- En el comparador de tickets, el botón `🔗 Vincular` aparece solo cuando la línea del ticket no coincide con ningún artículo de la lista activa (`!match`).
- Aunque el selector permite elegir productos de la base de precios (`state.catalog`), no existe todavía un cruce directo ni una etiqueta visual específica para vínculos resueltos únicamente contra el catálogo.

## [1.0.0]

### Añadido
- Estructura PWA completa con `index.html`, `manifest.json`, `sw.js` y soporte offline.
- Barra de navegación inferior de 5 accesos: **Lista**, **Escáner**, **Ticket**, **Historial** y **Ajustes**.
- Escáner de códigos de barras (EAN), OCR local con Tesseract.js y lectura de fotos de tickets mediante IA Gemini.
- Sincronización en la nube con Firebase Realtime Database, **Enlace Mágico** para compartir configuración en 1 toque y cifrado AES-GCM para datos sensibles (email y API Key).
- Base de precios editable por supermercado/cadena, importación de listas desde texto, exportación/importación de backup JSON, gráficas de gasto, modo oscuro y tour tutorial interactivo.