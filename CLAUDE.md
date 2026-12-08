# Morita · Página web

Sitio de la marca de joyería **Morita**. Este repositorio es la única fuente de la página: todas las mejoras se hacen aquí.

## Publicación
- Publicado con **GitHub Pages** desde la rama `main`, carpeta raíz: https://moritajoyeria.github.io/morita/
- Cada push a `main` se publica solo en unos minutos. No hace falta otro paso de despliegue.
- El sitio vive bajo la ruta `/morita/`: usa siempre rutas relativas (`assets/...`), nunca absolutas (`/assets/...`).
- GitHub Pages deja los archivos en caché del navegador 10 minutos: al cambiar `styles.css`, actualizar el `?v=` del enlace en `index.html` para que se vea de inmediato.
- `.nojekyll` evita que GitHub procese el sitio con Jekyll; no borrarlo.

## Forma de trabajo
- Comunicación y textos del sitio en **español**.
- Para cambios grandes o de diseño, trabajar en una rama y abrir un pull request; para ajustes pequeños se puede subir directo a `main`.
- Antes de subir, revisar la página en escritorio y celular (`python3 -m http.server` + capturas).

## Agentes
- `.claude/agents/director-creativo.md`: Director Creativo Senior. Úsalo para propuestas visuales, rediseños, mockups y dirección de arte; entrega tres propuestas en `propuestas/` con capturas.
- `.claude/agents/ux-designer.md`: UX Designer Senior. Úsalo para revisar la página y recibir comentarios priorizados de usabilidad, navegación, accesibilidad y conversión. Solo comenta, no cambia el sitio; sus informes van en `revisiones/` en la rama `revisiones`.

## Estructura
- `index.html`: página de inicio con diseño "Lámina" (propuesta 1 del director creativo, elegida por Andrea): primera pantalla a pantalla completa solo con el logo marfil sobre verde bosque #586F6B con grano (`assets/img/grano.svg`), sin encabezado (aparece al bajar); luego portada en gris claro #E2E2DE con la frase, los botones y el collage de la colección (enlace a la galería; ya no hay banda "Explora" aparte), misión, "Donde todo comienza" (texto de origen escrito por Andrea, sin foto; firma Andrea de la Peña · Fundadora de Morita y la cadena a la derecha), materiales (díptico: panel plata en piedra #B8B8AA y panel latón en oliva, fotos en arco, sin gráficas de composición), servicios sin fotos ni números, en tarjetas verde bosque con grano como la primera pantalla (tres columnas en escritorio; en celular apiladas y compactas para que las tres quepan en una pantalla; botones Explorar piezas, Agendar taller, Agendar reunión), agenda plegada en celular, galería de talleres, contacto. Materiales y Servicios llevan textura de lino sutil (`assets/img/lino.svg`). Menú desplegable en celular. Sin títulos de sección ni numeración, salvo "Donde todo comienza"; las fotos no llevan "Fig. N". Movimiento: imágenes y titulares se revelan al entrar en pantalla (clases `rv`, `rv-img` + IntersectionObserver) y paralaje suave en fotos (clase `mueve`); respeta prefers-reduced-motion.
- `galeria.html`: galería infinita para explorar las piezas (arrastrable, filtros, ficha por pieza). Las piezas se editan en su arreglo `piezas`.
- Agenda: constante `AGENDA_URL` en `index.html`, con la URL larga de la agenda de citas "experiencia creativa" de Google Calendar (enlace corto: https://calendar.app.google/5h8nJ4DSRCCmVwcq9). Se inserta con `?gv=true`. Vacía = botones de correo/Instagram.
- Galería de talleres: arreglo `taller` en `index.html`; fotos en `assets/img/talleres/`. Vacío = mensaje "muy pronto".
- `assets/css/styles.css`: estilos; colores y tipografías como variables en `:root`.
- `assets/img/`: logo y monograma en SVG (versiones oscura y `-claro`). **Isotipo: una sola cadena** (`cadena.svg`, `cadena-claro.svg`, `cadena-icono.svg` para el favicon). Andrea pidió usar solo una cadena como isotipo, no el monograma de dos cadenas; en "Donde todo comienza" va alineada a la derecha.
- `assets/img/catalogo/estudio/NN.jpg`: fotos de producto sobre fondo de estudio (1200×1500).
- `assets/img/catalogo/vida/NN.jpg`: fotos originales / en uso (960×1200).
- `docs/`: brand book en PDF y resumen de marca (`docs/marca.md`).

## Marca
- Paleta: #DDD5D0, #EFEEE7, #B8B8AA, #7F9183, #586F6B; texto #2A2A2A.
- Fondos alternos de sección en verde oliva claro #D6D8C4 (`--oliva`). A Andrea no le gusta el rosa claro #DDD5D0 como fondo: no usarlo en fondos.
- Tipografías: logo en Dream Avenue (solo como SVG), texto en Playfair Display, etiquetas en sans serif con mucho espaciado (Inter).
- Contacto: morita.joyeria@gmail.com · Instagram: https://www.instagram.com/morita.joyeria/
- Materiales: plata 925 y latón.
- Nombres y descripciones de las piezas son provisionales hasta que la dueña los confirme; no inventar materiales, piedras ni precios.
