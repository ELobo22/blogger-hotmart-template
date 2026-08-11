# Plantilla para Blog de Libros con Hotmart (Blogger)

> Una plantilla de Blogger optimizada para SEO, rápida y diseñada para promocionar y vender libros (físicos y digitales) a través de la plataforma Hotmart.


---

## Características principales

- **SEO avanzado**: Etiquetas meta dinámicas, canonical, Open Graph y datos estructurados (JSON‑LD) para mejorar el posicionamiento.
- **Rendimiento optimizado**: Lazy loading de imágenes, CSS crítico interno y scripts con `async`/`defer` para superar los Core Web Vitals.
- **Diseño Mobile‑First**: Responsivo, con tipografía legible y una paleta de colores cálida que evoca la lectura.
- **Estructura semántica**: Jerarquía correcta de encabezados (H1/H2) y uso de HTML5 semántico.
- **Widgets preparados**: Buscador, categorías, productos destacados (Hotmart), newsletter y entradas populares.
- **Botones de compra atractivos**: Estilo dorado (`#d97706`) con efectos de elevación para maximizar conversiones.

---

## Instalación

1. **Descarga** el archivo `template.xml` de este repositorio.
2. Ve a tu panel de **Blogger** → *Tema* → *Editar HTML*.
3. **Elimina todo** el contenido existente y **pega** el contenido de `template.xml`.
4. Haz clic en **Guardar**.

> ⚠️ Si recibes algún error de validación, asegúrate de que has copiado todo el código correctamente. Este archivo ya ha sido probado y está libre de errores.

---

## Personalización

### Colores y fuentes
Abre `template.xml` y busca la sección `:root` dentro de `<b:skin>`. Allí puedes cambiar:

- `--primary-dark`: Color principal de textos y encabezados.
- `--accent-gold`: Color de los botones de compra (cambia a tu color corporativo).
- `--bg-paper`: Fondo general del blog.

### Logo
Busca esta línea en el `<header>`:

```xml
<img alt='Logo' src='https://tu-dominio.com/logo.png' width='180' height='55'/>