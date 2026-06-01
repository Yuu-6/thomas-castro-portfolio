# Thomas Castro — Portafolio Personal

Portafolio personal de **Thomas Castro**, Diseñador de Interacción Digital egresado de la Universidad Gabriela Mistral, Santiago de Chile.

🌐 **Live:** [thomas-castro-portfolio.netlify.app](https://thomas-castro-portfolio.netlify.app)

---

## Sobre el proyecto

Portafolio de página única construido en **HTML, CSS y JavaScript puro** — sin frameworks ni dependencias externas. Todo el contenido (imágenes y videos) está embebido en base64 directamente en el archivo, permitiendo compartirlo como un único archivo autocontenido.

## Tecnologías

| Herramienta | Uso |
|---|---|
| HTML5 + CSS3 | Estructura y estilos |
| JavaScript (Vanilla) | Interactividad y animaciones |
| Google Fonts | Syne, DM Sans, DM Mono |
| Netlify | Hosting gratuito |

## Secciones del portafolio

| Sección | Contenido |
|---|---|
| **Hero** | Nombre, descripción, estadísticas animadas y preview de FinSage |
| **Marquee** | Banda animada con habilidades (Motion Graphics, UX/UI, Figma…) |
| **Sobre mí** | Habilidades técnicas, experiencia y frase personal |
| **Proyectos** | 5 proyectos reales de práctica en Brecha Digital Consultores |
| **FinSage** | Proyecto de título — App financiera para Pymes con carrusel |
| **Delibest** | Videojuego educativo de game design |
| **Contacto** | Email, teléfono y LinkedIn |

---

## Historial de mejoras paso a paso

### 1. Barra de progreso de scroll
- Se añadió un `<div id="sp">` fijo en la parte superior de la página
- Línea roja de 2px que crece de izquierda a derecha al scrollear
- Calculada con `scrollY / (scrollHeight - innerHeight) * 100`

### 2. Animación underline en navegación
- Los links del nav tienen un pseudo-elemento `::after` con `right: 100%` por defecto
- Al hacer hover (o al activarse), `right` transiciona a `0` → subrayado rojo deslizante
- Un `IntersectionObserver` detecta la sección visible y agrega la clase `.act` al link correspondiente

### 3. Contador animado en estadísticas del hero
- Los números del hero (6+, 5, 2, 360°) se animan desde 0 al entrar en el viewport
- Función `countUp()` con `requestAnimationFrame` y easing ease-out cúbico: `1 - Math.pow(1 - p, 3)`
- Se activan una sola vez gracias a un flag `counted = false`

### 4. Hover en tarjetas y elementos interactivos
- **Stats del hero** → `translateY(-3px)` + sombra suave
- **Skill chips** → fondo blanco + borde rojo
- **Tarjetas de proyectos** → `translateY(-2px)` + `border-radius: 12px`
- **Items de FinSage** → `translateX(4px)`
- **Links de contacto y documentos** → `translateX(3-4px)`
- **Botones** → `scale(0.97)` al hacer click (`:active`)

### 5. Carrusel FinSage
Reemplazó la grilla estática de 2 columnas por un carrusel interactivo:

- **8 pantallas**: Welcome, Login, Signup, Dashboard, Reportes, Transacciones, Asesor Chat, Settings
- **Flechas prev/next** con hover teal y backdrop-filter blur
- **Dots indicadores** — el activo se muestra como píldora alargada teal
- **Contador** — muestra "slide actual / total" (ej: `3 / 8`)
- **Swipe táctil** — detecta `touchstart`/`touchend` para navegar en mobile
- **Lightbox** — clic en cualquier slide abre la imagen a pantalla completa

### 6. Correcciones de texto

| Antes | Después |
|---|---|
| `ETitulado en Diseño en Interaccion Digital` | `Titulado en Diseño en Interacción Digital` |
| `Diseno con proposito` | `Diseño con propósito` |

### 7. Hosting en Netlify
- Sitio publicado en [thomas-castro-portfolio.netlify.app](https://thomas-castro-portfolio.netlify.app)
- Deploy via Netlify API usando token personal y `curl`
- Archivo `_headers` para forzar `Content-Type: text/html` (necesario por el tamaño del archivo con base64 embebido)

---

## Archivos del repositorio

```
├── index.html         → Portafolio completo (HTML + CSS + JS + imágenes/videos base64)
├── _headers           → Configuración de headers para Netlify
├── netlify.toml       → Configuración adicional de Netlify
└── README.md          → Este archivo
```

---

© 2025 Thomas Castro — Santiago, Chile
