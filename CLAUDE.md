# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Sitio estático con [Pelican](https://getpelican.com/) para el catálogo de productos de ChepeCarlos3D — impresión 3D en El Salvador. El contenido se escribe en Markdown, el motor genera HTML estático, y el contenedor Docker sirve el resultado con Nginx.

## Comandos frecuentes

```bash
# Instalar dependencias (usa uv)
make install

# Servidor local con recarga automática
make devserver

# Generar sitio estático (incluye optimización de imágenes)
make html

# Optimizar imágenes de productos (incremental)
make optimize-images

# Reprocesar todas las imágenes
make optimize-images-force

# Reporte de ahorro de espacio original vs WebP
make optimize-images-report

# Generar para producción
make publish
```

Prueba local con Docker:
```bash
SITEURL=http://localhost:8000 INSTAGRAM_SYNC=0 docker compose up --build
```

## Arquitectura

```
content/productos/<categoria>/<slug>.md   ← artículos de productos
content/resenas/<nn>-<nombre>.md          ← reseñas de Google Maps del inicio (YAML nombre/estrellas/fecha + texto; orden por nombre de archivo; excluidas de artículos)
content/images/productos/<categoria>/     ← imágenes originales
content/images_opt/productos/<categoria>/ ← WebP generados por optimize_images.py (foto.webp ≤1600px + foto.thumb.webp ≤640px)
theme/templates/                          ← plantillas Jinja2 personalizadas
plugins/auto_gallery.py                   ← plugin local (galería + aliases bilingues + variaciones)
scripts/                                  ← optimize_images, report_image_savings, sync_instagram_feed
pelicanconf.py                            ← configuración de desarrollo
publishconf.py                            ← configuración de producción (extiende pelicanconf.py)
```

**Plugin `auto_gallery`**: hace varias cosas a la vez —
1. Registra aliases en español para los metadatos (ver tabla en `GUIA_PRODUCTOS.md`).
2. Descubre automáticamente las imágenes del directorio `gallerydir` y las expone como `article.auto_gallery`.
3. Expone los filtros Jinja2 `optimized_image` y `optimized_gallery` para servir WebP cuando existen, o la imagen original como fallback. `resolve_thumb()` devuelve la miniatura `.thumb.webp` (tarjetas, miniaturas de galería); úsala en cualquier imagen que se muestre chica.
4. Parsea `variacion` (front matter YAML anidado, ver más abajo) en `article.variaciones`, resuelve imagen/galería por variación, y calcula `article.price_min`/`price_max`/`price_range` para catálogo.
5. Genera una página extra por cada opción con foto propia (`<slug>-<opcion>.html`, ej. `base-control-ps5-xbox-switch-pokebola.html`) con su `og:image`, para que la vista previa en WhatsApp/Facebook muestre esa variación. Su canonical apunta a la página principal. El JS de `article.html` cambia la URL a esa página al elegir la opción; las variaciones sin foto van como `?grupo=opcion`.

**Rutas cortas**: en el front matter se puede escribir `galeria: onepiece/luffy/` en lugar de `images/productos/onepiece/luffy/`; el plugin resuelve la ruta completa automáticamente.

**Plugin `yaml_metadata`** (`pelican-yaml-metadata`, en `PLUGINS` antes de `auto_gallery`): habilita un encabezado YAML real (delimitado por `---`) en archivos `.md` que lo necesiten — necesario para `variacion` (estructura anidada que el parser de metadatos plano de Pelican no soporta). Retrocompatible: si el archivo no tiene `---`, usa el parser plano de siempre. Ver sección "Variaciones de producto" en `GUIA_PRODUCTOS.md` para la sintaxis completa y cómo agregar campos dinámicos por variación (ej. `altura`).

**Páginas de catálogo y búsqueda**: se generan desde `TEMPLATE_PAGES` (`catalog.html` → `/catalogo/index.html`, `search.html` → `/buscar/index.html`), no como artículos normales de Pelican.

## Crear o editar un producto

1. Copia la plantilla de `PLANTILLA_PRODUCTO.md`.
2. Guarda el archivo en `content/productos/<categoria>/<slug>.md`.
3. Coloca las imágenes en `content/images/productos/<categoria>/<slug>/`.
4. Ejecuta `make devserver` para previsualizar.

Los campos del front matter pueden estar en español o inglés (ver `GUIA_PRODUCTOS.md`). **Siempre incluye `Date:` además de `fecha:`** porque Pelican lo requiere internamente para procesar el artículo.

## Despliegue

Sitio en producción: **https://chepecarlos3d.com/**

El build de producción se realiza con Dokploy apuntando al `Dockerfile` de este repositorio. Variables de entorno relevantes:
- `SITEURL` — URL pública final (obligatoria en producción): `https://chepecarlos3d.com`.
- `FACEBOOK_PIXEL_ID` — activa el Meta Pixel si está definida.
- `GOOGLE_ANALYTICS_ID` — ID de medición GA4 (`G-4D73J2SG7W`); activa Google Analytics si está definida. Registra `generate_lead` en clics a WhatsApp.
- `INSTAGRAM_SYNC` — `0` por defecto; `1` sincroniza el feed durante el build (puede fallar por rate-limiting de Instagram).
