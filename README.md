# Portafolio personal — Eriel Nicasio

![Vista previa del portafolio](docs/preview.jpg)

Sitio personal de presentación profesional. Reúne una introducción, una selección de proyectos, áreas de interés y enlaces de contacto.

- **Sitio publicado:** https://erielnicasio.github.io/
- **Repositorio:** https://github.com/erielnicasio/erielnicasio.github.io
- **Publicación:** GitHub Pages · rama <code>main</code> · directorio raíz

## Qué incluye

- Presentación personal y navegación entre secciones.
- Galería de proyectos propios y colaboraciones.
- Descripción de tecnologías y áreas de interés.
- Enlaces a GitHub y contacto.
- Diseño adaptable a escritorio y móvil.
- Menú móvil accesible y enlace para saltar al contenido.

## Proyectos destacados

| Proyecto | Descripción | Enlace |
|---|---|---|
| Ayuda a un tercero | Plataforma de demostración para apoyo comunitario, casos, donaciones y marketplace. | [Repositorio](https://github.com/erielnicasio/ayuda-a-un-tercero) |
| Sitio Monte Plata | Propuesta de portal municipal con servicios, noticias e información ciudadana. | [Demo pública](https://ayuntamientomonteplata.netlify.app/) |
| Biblioteca Digital Escolar | Proyecto local de catálogo y consulta de recursos educativos; no está publicado todavía. | Vista previa en el portafolio |
| Burger King Chatbot | Colaboración desarrollada para una compañera; el repositorio está en su cuenta. | [Repositorio](https://github.com/nicomoreno02/burger-king-chatbot) |

## Cómo está construido

- **HTML5:** estructura semántica y secciones del sitio.
- **CSS3:** diseño visual, tipografía, componentes y adaptación responsive.
- **JavaScript vanilla:** interacción del menú móvil y actualización del año del pie de página.
- **Google Fonts:** tipografías Manrope y DM Mono.

No utiliza frameworks frontend ni un proceso de compilación.

## Ejecutarlo localmente

1. Clona el repositorio:

   ~~~bash
   git clone https://github.com/erielnicasio/erielnicasio.github.io.git
   cd erielnicasio.github.io
   ~~~

2. Inicia un servidor estático:

   ~~~bash
   python -m http.server 8000
   ~~~

3. Abre <code>http://localhost:8000</code> en el navegador.

También puedes abrir <code>index.html</code> directamente.

## Estructura

~~~text
index.html      Contenido y secciones del portafolio
styles.css      Estilos, diseño responsive y componentes
script.js       Menú móvil y pequeños comportamientos
favicon.svg     Icono del sitio
docs/           Capturas para documentación
~~~

## Publicación

El repositorio está configurado para GitHub Pages usando la rama <code>main</code> y la carpeta raíz. Los cambios enviados a esa rama actualizan el sitio.

---

Desarrollado por **[Eriel Nicasio](https://github.com/erielnicasio)**.
