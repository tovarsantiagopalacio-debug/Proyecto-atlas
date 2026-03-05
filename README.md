# ShieldNet — Cybersecurity for Modern Business

Landing page profesional para **ShieldNet**, una plataforma ficticia de ciberseguridad enfocada en proteger negocios modernos.

## Vista general

La página presenta los servicios de ShieldNet a través de un diseño limpio y moderno, con las siguientes secciones:

- **Hero** — Encabezado con imagen de fondo, título principal y llamada a la acción.
- **Características** — Tres tarjetas que destacan funciones clave: Anti-spam, Phishing Detect y Smart Scan.
- **Vista previa del panel** — Sección con fondo diagonal verde que muestra el dashboard de seguridad.
- **Seguridad y confiabilidad** — Información sobre cifrado, cumplimiento normativo y disponibilidad.
- **Planes y precios** — Tres opciones de suscripción: Startup (gratis), Premium ($10/mes) y Professional ($30/mes).
- **Clientes** — Logos de empresas asociadas con efecto hover.
- **Contacto** — Formulario funcional con validación y mensaje de confirmación.
- **Modales** — Ventanas emergentes con información detallada y selección de plan.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **HTML5** | Estructura semántica de la página |
| **CSS3** | Estilos, animaciones, diseño responsivo y efectos visuales (gradientes, clip-path, backdrop-filter) |
| **JavaScript (Vanilla)** | Interactividad: modales, scroll suave, envío de formulario y selección de planes |
| **Google Fonts** | Tipografías: Montserrat (títulos) y Open Sans (cuerpo) |
| **Font Awesome 6** | Iconos vectoriales para la interfaz |

## Estructura del proyecto

```
codigo/
├── index.html        # Página principal
├── style.css         # Hoja de estilos
├── README.md         # Este archivo
└── images/           # Imágenes del sitio
    ├── banner-bk.jpg
    ├── contact-bk.jpg
    ├── logo.png
    ├── feature-1.png
    ├── feature-2.png
    ├── smart-protect-1.jpg
    ├── smart-protect-2.jpg
    ├── smart-protect-3.jpg
    ├── client-1.png
    ├── client-2.png
    ├── client-3.png
    ├── client-4.png
    ├── client-5.png
    └── client-6.png
```

## Cómo ejecutar

No requiere instalación ni servidor. Solo abre el archivo `index.html` en cualquier navegador web moderno.

```bash
# Opción 1: abrir directamente
open index.html

# Opción 2: usar un servidor local con Python
python3 -m http.server 8080
```

## Características técnicas

- **Diseño responsivo** — Se adapta a todos los dispositivos mediante 5 breakpoints (ver tabla abajo).
- **Scroll suave** — Navegación fluida entre secciones con `scrollIntoView`.
- **Modales interactivos** — Se abren con animación, se cierran con clic fuera o tecla Escape.
- **Formulario de contacto** — Validación HTML5, mensaje de éxito con animación y reinicio automático.
- **Fondos diagonales** — Efecto visual con `clip-path` en las secciones de características.
- **Sin dependencias** — Proyecto completamente estático, sin frameworks ni herramientas de build.

## Media Queries (Diseño responsivo)

La página utiliza 5 breakpoints para adaptarse a cualquier tamaño de pantalla:

| Breakpoint | Dispositivo | Ajustes principales |
|---|---|---|
| **1280px en adelante** | Monitores y pantallas grandes | Padding amplio (10%), tipografía más grande |
| **921px – 1279px** | Laptops y pantallas medianas | Gaps e imágenes ligeramente reducidos |
| **769px – 920px** | Tablets en horizontal | Tamaños intermedios, tarjetas más compactas |
| **481px – 768px** | Tablets en vertical | Layout en columna, secciones apiladas, precios en lista |
| **480px o menos** | Móviles | Todo en columna, textos y botones más pequeños, footer centrado, modales adaptados |

Cada breakpoint ajusta de forma progresiva: tamaños de fuente, padding, gaps, dirección del layout, clip-paths diagonales, tamaño de imágenes y ventanas modales.
