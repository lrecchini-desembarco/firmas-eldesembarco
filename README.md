# Firmas · El Desembarco

Generador de firmas de email corporativas para **El Desembarco**, **Mr. Tasty** y **Mila & Go**.
Autogestión por el propio empleado: completa sus datos, previsualiza y copia la firma lista para pegar en Gmail.

> **Demo:** `https://<usuario>.github.io/<repo>/` (completar tras publicar en GitHub Pages)

![preview](docs/preview.png)

---

## Qué hace

- Formulario en vivo: **nombre, puesto, teléfono, email y web** con vista previa instantánea.
- **Logos por marca** (El Desembarco / Mr. Tasty / Mila & Go), activables de forma independiente.
- **Íconos y logos embebidos en base64**: la firma es 100 % autocontenida, no depende de ningún hosting ni URL externa.
- **Copiar firma** (con formato, lista para pegar), **Copiar HTML** y **Descargar .html**.
- **localStorage**: cada empleado conserva sus datos en su navegador entre sesiones.
- **Intro de bienvenida** con saludo según la hora (Buen día / Buenas tardes / Buenas noches).

---

## Cómo instalar tu firma en Gmail

1. Abrí el generador y completá tus datos.
2. Hacé clic en **Copiar firma**.
3. En Gmail: **⚙ Configuración → Ver toda la configuración → pestaña General → Firma**.
4. Creá una firma nueva (o editá la existente) y **pegá** (Ctrl/Cmd + V).
5. Asigná esa firma como predeterminada para correos nuevos y respuestas. **Guardar cambios**.

> Si el botón "Copiar firma" no funciona en algún navegador, usá **Descargar .html**, abrí el archivo y copiá la firma desde ahí; o usá **Copiar HTML** y pegalo en el modo HTML.

---

## Para administración: editar logos y marcas

Los tres logos vienen precargados en base64 (versión **blanca**, pensada para el fondo negro de la firma).

- **Reemplazar un logo por un GIF animado u otra versión:** abrí *Avanzado · URLs de logos* en el panel y pegá la URL pública (https) del archivo. Eso reemplaza al base64 precargado.
- **Cambiar los logos por defecto:** se regeneran desde los archivos fuente con el script de íconos/logos (ver *Desarrollo*).

---

## Arquitectura

Un **único archivo HTML autocontenido** (`index.html`). Sin build, sin dependencias de runtime.

| Capa | Detalle |
|---|---|
| Panel (UI) | HTML + CSS + JS vanilla. Tipografías Space Grotesk + Inter (Google Fonts). |
| Firma exportada | HTML **email-safe**: `<table>` + estilos **inline**, sin flex/grid ni clases CSS. |
| Imágenes | Íconos (teléfono, mail, web, redes) y logos como **PNG en base64**. Gmail los soporta inline. |
| Persistencia | `localStorage` (datos del empleado + selección de logos). |
| Hosting | Estático puro → GitHub Pages, Vercel, Hostinger, cualquier servidor de archivos. |

**Por qué tablas + inline:** Gmail y Outlook ignoran CSS moderno (flexbox, grid, clases externas). Las firmas robustas se construyen con tablas y estilos inline.

**Por qué base64:** Gmail no renderiza SVG y depender de URLs de íconos es frágil. Embebidos en base64, la firma viaja completa y se ve igual aunque el hosting de imágenes se caiga.

---

## QA / Compatibilidad

Suite automatizada (Playwright + BeautifulSoup) — **14/14 checks OK**:

- HTML parsea y es email-safe (tablas, inline, sin flex/grid/clases).
- Las 6 imágenes base64 son válidas y decodifican.
- Escape de caracteres conflictivos (`< > & " '`) → sin riesgo de inyección.
- Links `mailto:` y `https://` correctos.
- Render idéntico al previsualizado al aislar la firma.
- Botón Descargar produce HTML válido.
- Peso de la firma ≈ 63 KB.

| Cliente | Estado |
|---|---|
| Gmail (web / Workspace) | ✅ Completo (logos, íconos, redondeo, base64) |
| Apple Mail / iOS Mail | ✅ |
| Outlook web | ✅ |
| Outlook escritorio (Windows) | ⚠️ Esquinas rectas (no soporta `border-radius`); GIF animado se congela en el primer frame. El resto se ve bien. |

---

## Desarrollo

No requiere toolchain: editás `index.html` y listo.

**Regenerar íconos / logos base64** (opcional, si cambian las fuentes):

```bash
pip install pillow cairosvg --break-system-packages
python3 gen_icons.py        # genera los íconos (círculo naranja + glifo)
# convertir logos WebP/PNG a base64 retina y embeberlos en index.html
```

**Correr el QA:**

```bash
pip install playwright beautifulsoup4 lxml --break-system-packages
python3 -m playwright install chromium
python3 qa.py
```

---

## Deploy en GitHub Pages

1. Subí el repo a GitHub (ver comandos abajo).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch.**
3. **Branch: `main` · carpeta `/ (root)` → Save.**
4. En 1-2 minutos queda online en `https://<usuario>.github.io/<repo>/`.

El archivo `.nojekyll` evita el procesamiento Jekyll (innecesario para HTML plano).

---

## Limitaciones conocidas

- **Outlook escritorio:** sin esquinas redondeadas; GIF animado estático. (Para Workspace/Gmail no aplica.)
- **localStorage** es por navegador/dispositivo, no es un directorio central. Para centralizar los datos por empleado, la evolución natural es leer un Google Sheet vía gviz.
- La intro usa la hora local del dispositivo del empleado.

---

*Mantenido por Sistemas · El Desembarco — sistemas@eldesembarco.com*
