# Portafolio | Soranny Cuesta · SC.dev

Portafolio personal de **Soranny**, desarrolladora Full Stack Java en formación. Presenta mis proyectos, mi ruta de aprendizaje, mis herramientas y cómo contactarme. Está pensado para que quien lo revise entienda rápido qué sé hacer y cómo trabajo.

🔗 **Ver el portafolio:** _agrega aquí la URL publicada_
💼 **LinkedIn:** [soranny-cuesta-java-developer](https://www.linkedin.com/in/soranny-cuesta-java-developer/)
✉️ **Correo:** sc.fullstack.dev@gmail.com

<!-- Cuando tengas una captura del sitio completo, agrégala aquí:
![Vista del portafolio](img/captura-portafolio.png) -->

## ¿Qué incluye?

- **Inicio** con presentación, foto, botón para descargar el CV y datos rápidos (Scrum, APIs, Java).
- **Proyecto destacado:** Parche Gol, con un resumen del caso (problema, mi aporte y lo que aprendí).
- **Otros proyectos** con vista previa, etiqueta de tecnologías, botón _Ver demo_ y enlace al código.
- **Mi ruta:** dónde empecé, dónde estoy y hacia dónde voy.
- **Herramientas** de frontend y de backend/trabajo en equipo.
- **Sobre mí** con ficha rápida y **contacto**.

### Detalles de experiencia de uso

- Barra de navegación fija, con la sección activa resaltada.
- Menú tipo hamburguesa en celular (Bootstrap).
- Botón para volver arriba.
- **Versión en español e inglés** con un selector ES / EN (se recuerda la elección).
- Aparición suave de los bloques al hacer scroll.
- Diseño responsivo (celular, tablet y computador).

## Proyectos que presenta

| Proyecto | Descripción | Tecnologías |
| --- | --- | --- |
| **Parche Gol** (destacado) | Plataforma web de reservas de canchas de fútbol de barrio. | Java, Spring Boot, MySQL, Scrum |
| **Colombia en un plato** | Landing page interactiva de comercio electrónico sobre la gastronomía colombiana. | Bootstrap, JavaScript |
| **Energía verde** | SPA para visualizar, filtrar y analizar datos de energías renovables a nivel mundial. | SPA, análisis de datos |
| **Barbería Estilo Urbano** | Sitio para presentar una barbería, sus servicios y tendencias de cortes. | HTML, CSS, JS |
| **Explora Colombia** | Explora regiones, departamentos y municipios con la API Colombia. | JavaScript, API |
| **Mini Rick Morty Dex** | Busca y navega personajes con la API de Rick and Morty. | JavaScript, API |

## Tecnologías usadas en este sitio

- **HTML5** y **CSS3** (estilos propios, con variables CSS).
- **JavaScript** sin frameworks (menú activo, idioma, animaciones al scroll, botón de subir).
- **Bootstrap 5.3.3** (rejilla, barra de navegación y utilidades), cargado desde CDN.
- **Google Fonts:** Fraunces, Work Sans y Caveat.

## Estructura del proyecto

```
.
├── index.html
├── styles.css
├── script.js
├── img/
│   ├── logo.svg
│   ├── soranny.png
│   └── proyectos/
│       ├── parche-gol.png
│       ├── colombia-en-un-plato.png
│       ├── energia-verde.png
│       ├── estilo-urbano.png
│       ├── explora-colombia.png
│       └── rick-morty-dex.png
└── cv/
    └── Hoja-de-vida-Soranny-Cuesta-Murillo.pdf
```

## Cómo ejecutarlo en local

No necesita instalación ni compilación.

1. Clona el repositorio:
   ```bash
   git clone https://github.com/sorannycuesta/NOMBRE-DEL-REPOSITORIO.git
   ```
2. Abre `index.html` en el navegador, o usa una extensión como **Live Server** en VS Code.

Necesitas conexión a internet para cargar Bootstrap y las fuentes.

## Cómo personalizarlo

- **Capturas de proyectos:** guarda cada imagen en `img/proyectos/` con el nombre de la lista de arriba (recomendado: 1600×1000 px, tomada de la parte superior del sitio). Si no existe, el sitio muestra una portada de color.
- **Foto de perfil:** reemplaza `img/soranny.png`. Si no carga, se muestra el monograma "S".
- **Textos en inglés:** están en el atributo `data-en` de cada elemento en `index.html`.
- **Colores y tipografías:** se definen como variables al inicio de `styles.css`.

## Publicación

El sitio es estático, así que puede publicarse en **GitHub Pages** (Settings → Pages) o en **Vercel**.

## Autora

**Soranny Cuesta Murillo** · Desarrolladora Full Stack Java en formación · Medellín, Colombia.

© 2026 Soranny · SC.dev