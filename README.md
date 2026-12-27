# Lili Beauty · Tienda Web + App Admin Móvil + Plan de Negocio

Proyecto completo del emprendimiento de maquillaje digital de **Osbardelin**, publicado en **GitHub Pages**.

## Enlaces en vivo
- **Tienda / Catálogo público (para clientas):** https://osbardelin.github.io/Lili-Beauty/
- **App Admin móvil (gestión privada):** https://osbardelin.github.io/Lili-Beauty/admin.html
- **Guía Visual de Uso (con capturas):** https://osbardelin.github.io/Lili-Beauty/Guia.html
- **Plan de Negocio interactivo:** https://osbardelin.github.io/Lili-Beauty/plan-de-negocio.html

## Archivos del proyecto
- `index.html` — **Catálogo público para clientas** (100% limpio sin botones técnicos, grilla de 2 columnas en celular, Opción B transparente con precio oficial SHEGLAM + desglose, selector de tonos y carrito conectado a WhatsApp `+58 412-6289001`).
- `admin.html` — **App Privada de Administración** (diseñada para usar con una sola mano en el celular con barra inferior fija de 4 pestañas: *Inicio, Productos, Tienda y Publicar*; protegida con contraseña cifrada en SHA-256 editable desde el panel).
- `plan-de-negocio.html` — **Plan de Negocio paso a paso** (calculadora de precios, proyecciones, guiones de WhatsApp y checklist interactivo de 90 días).
- `Guia.html` — **Guía visual paso a paso** con 10 capturas reales explicando el catálogo y cada función del Admin en lenguaje simple.
- `data/productos.js` — **Base de datos editable** con configuración de tienda y los 10 productos iniciales reales de SHEGLAM.
- `img/` — **Fotos reales de los productos** en formato `.webp` ligero almacenadas localmente.

---

## Cómo publicar en otra cuenta de GitHub (3 pasos)
1. Crea un repositorio público nuevo en [github.com](https://github.com) (ej. `Lili-Beauty`).
2. Sube el contenido completo de esta carpeta (`index.html`, `admin.html`, `plan-de-negocio.html`, `data/` e `img/`).
3. Ve a **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)` → Save**.
   - **Link para tus clientas (bio de Instagram / WhatsApp):** `https://TU-USUARIO.github.io/Lili-Beauty/`
   - **Link privado para ti (guárdalo en la pantalla de inicio de tu celular):** `https://TU-USUARIO.github.io/Lili-Beauty/admin.html`

---

## Cómo gestionar y publicar cambios desde tu celular (`admin.html`)
1. Abre `admin.html` en el navegador del celular e ingresa tu contraseña privada *(puedes cambiarla cuando quieras en la pestaña **Tienda → Seguridad**)*.
2. Toca el menú del navegador → **"Añadir a pantalla de inicio"** para tenerlo como app privada en tu teléfono.
3. En **Productos** puedes tocar `Inmediata ↔ Encargo` en 1 clic, editar precios o tocar **`+ Nuevo`** para agregar productos subiendo la foto directo desde tu galería.
4. En **Publicar** tienes dos formas de llevar tus cambios a todas tus clientas:
   - **1 Toque (Automático):** Conecta un *Fine-grained Personal Access Token* de GitHub (con permiso *Contents: Read and write* solo para tu repositorio) y toca **Publicar ahora en GitHub Pages**. El token queda guardado únicamente en tu celular y nunca se publica en el catálogo.
   - **Manual:** Toca **Descargar `productos.js`** (o *Copiar código*) y reemplaza `data/productos.js` en GitHub.
