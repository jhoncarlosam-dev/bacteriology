# Bacteriology — Sitio web profesional

Landing page estática para **Marcela Gómez**, bacterióloga y especialista en estética facial en Bogotá. Presenta servicios clínicos y estéticos con enfoque en ciencia, seguridad microbiológica y atención personalizada.

## Características

- Diseño responsive (móvil, tablet y escritorio)
- Modo claro / oscuro con persistencia en la sesión
- Navegación suave entre secciones
- Menú hamburguesa en pantallas pequeñas
- Botón flotante de WhatsApp para agendar citas
- Formulario de contacto con validación básica en el cliente
- Tipografías Google Fonts (Poppins, Merriweather) e iconos Font Awesome

## Secciones del sitio

| Sección | Contenido |
|---------|-----------|
| Inicio | Hero con llamada a la acción |
| Sobre mí | Perfil profesional y ubicación |
| Servicios | Bacteriología clínica y estética facial / Botox |
| ¿Por qué una bacterióloga? | Diferenciadores basados en ciencia |
| Protector solar | Artículo educativo sobre microbioma cutáneo |
| Testimonios | Opiniones de pacientes |
| Contacto | Formulario, datos y redes sociales |

## Tecnologías

- HTML5
- CSS3 (variables y media queries)
- JavaScript vanilla (sin frameworks ni build step)

## Cómo usar el proyecto

No requiere instalación de dependencias. Opciones para ver el sitio localmente:

### Abrir directamente

Haz doble clic en `index.html` o ábrelo desde el navegador.

### Servidor local (recomendado)

Con Python:

```bash
python -m http.server 8000
```

Luego visita [http://localhost:8000](http://localhost:8000).

Con Node.js (`npx`):

```bash
npx serve .
```

## Personalización

Antes de publicar en producción, revisa y actualiza en `index.html`:

- Número de WhatsApp (`wa.me/57...`)
- Correo electrónico y dirección del consultorio
- Enlaces a redes sociales (Instagram, LinkedIn, Facebook)
- Imágenes (actualmente placeholders de Unsplash)
- Textos de testimonios y servicios según la oferta real

## Estructura del repositorio

```
bacteriology/
├── index.html    # Página completa (markup, estilos y scripts)
└── README.md     # Este archivo
```

## Despliegue

Puedes publicar el sitio de forma gratuita en:

- [GitHub Pages](https://pages.github.com/) — activa Pages desde la rama `main` y carpeta raíz
- [Netlify](https://www.netlify.com/) o [Vercel](https://vercel.com/) — arrastra la carpeta o conecta el repositorio

## Licencia

Proyecto de uso personal / profesional. Ajusta la licencia según tus necesidades.

## Autor

Desarrollado para el portafolio profesional de Marcela Gómez — Bacterióloga & Estética Avanzada, Bogotá.
