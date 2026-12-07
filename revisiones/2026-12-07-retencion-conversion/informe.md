# Revisión UX · Retención y conversión · 7 dic 2026

Páginas revisadas: `index.html` y `galeria.html` (rama `main`), en escritorio (1440 px) y celular (390 px). Hice clic de verdad en el menú del celular, "Agendar", "Explora la colección", las fichas de la galería, "Consultar precio", los filtros y "Inicio". También probé con teclado y medí contrastes y tamaños. No hubo errores en la consola.
*Nota:* en este entorno la agenda de Google Calendar se ve vacía porque el servidor de Google está bloqueado. En el sitio real sí carga, así que no la cuento como fallo.

## 1. Resumen

La página se ve cuidada y transmite muy bien la personalidad de Morita: el diseño, las fotos y la historia de Andrea generan confianza. El problema es que **quien llega con ganas de comprar tiene que buscar mucho y luego no encuentra lo que necesita para decidirse**. Los productos aparecen hasta la cuarta pantalla, la ficha de cada pieza no tiene precio, material ni medidas, y el único camino para comprar es mandar un correo. Las 3 mejoras con más impacto:

1. **Completar la ficha de cada pieza y dar más formas de pedirla:** precio o rango, material y medidas, y un botón de WhatsApp o Instagram además del correo.
2. **Mostrar piezas antes en la página de inicio:** subir la banda "Explora la colección" y que cada foto abra su pieza.
3. **Darle información concreta a los talleres y a las piezas personalizadas** (precio, duración, lugar, qué incluye) y separar las dos ofertas en la agenda.

## 2. Lo que funciona bien (conviene no perderlo)

- **Portada clara en escritorio y celular:** se reconoce la marca al instante, y el botón oscuro "Explora la colección" es el que más llama la atención. Así debe ser, porque es la acción principal.
- **El botón "Explorar piezas" en el encabezado fijo** acompaña toda la visita. Es la forma más rápida de llegar a la galería.
- **"¿Quién es Morita?"**: el retrato y el texto en primera persona ("Me gusta observar") generan cercanía. En marcas pequeñas, conocer a la persona que hace las piezas es uno de los motivos más fuertes para comprar.
- **La galería es atractiva y dan ganas de explorarla.** Las fichas se abren bien al tocarlas en el celular, el botón de cerrar es fácil de tocar (44 px) y Escape la cierra.
- **"Consultar precio" ya pone el nombre de la pieza en el asunto del correo.** Es un buen detalle: Andrea sabe de inmediato por cuál pieza le preguntan.
- **Los botones "Agendar" llevan exactamente a la agenda**, que queda visible debajo del encabezado. El menú del celular abre, cierra y lleva a cada sección sin problemas.
- **Buen contraste de texto en general** (casi todo supera el mínimo recomendado de 4.5:1) y botones de buen tamaño (50 px).

## 3. Comentarios priorizados

### ALTA 1 · La ficha de la pieza no tiene lo que alguien necesita para decidirse
- **Dónde:** galería, ficha de cada pieza (escritorio y celular).
- **Qué pasa:** la ficha muestra tipo, nombre, una línea de descripción y "Consultar precio". No dice precio, material (plata 925 o latón), medidas, si hay disponibilidad, si se hace sobre pedido ni cuánto tarda. En escritorio queda un espacio vacío grande entre las fotos y el botón (captura 02).
- **Por qué afecta:** en tiendas en línea, lo que más hace que la gente se vaya sin comprar es no encontrar el precio ni los datos básicos. Pedir el precio por correo es un paso extra que muchas personas no dan: lo dejan "para luego" y no regresan. Además, el material es justo lo que Morita explica con tanto cuidado en la página de inicio, pero no aparece en la pieza.
- **Recomendación:** en el espacio vacío, agregar una lista corta en el mismo estilo de etiquetas de la marca: *Material · Medidas · Precio (o "desde $…") · Tiempo de entrega o "pieza única"*. Si Andrea prefiere no publicar precios, un rango ("desde $X") ya reduce mucho la duda. Esa lista también puede llevar un enlace "Cómo cuidarla" que lleve a Materiales.
- **Capturas:** `02-ficha-escritorio.png`, `03-ficha-celular.png`.

### ALTA 2 · El único camino para comprar es un correo
- **Dónde:** "Consultar precio" en la ficha; Contacto en la página de inicio.
- **Qué pasa:** el botón abre la aplicación de correo (`mailto:`). Quien no tiene una configurada (muy común en computadoras y en celulares donde se usa Gmail desde el navegador) da clic y no pasa nada, o se abre una aplicación que no usa. El correo además llega sin texto, solo con el asunto.
- **Por qué afecta:** cada paso extra o cada sorpresa al contactar hace que se pierdan consultas. En México la gente suele preferir WhatsApp o el mensaje directo de Instagram para preguntar por una pieza, porque es inmediato.
- **Recomendación:**
  - Botón principal: **"Pedir por WhatsApp"** (si Andrea quiere usarlo) con un mensaje listo: "Hola, me interesa la pieza *Set Ondas*…". Debajo, "Escribir por Instagram" y "Correo".
  - Si el correo sigue, que el mensaje lleve texto ya escrito ("Hola Andrea, me interesa *Set Ondas*. ¿Me compartes precio y disponibilidad?") y un botón para **copiar el correo** con un clic.
  - Agregar una frase que dé confianza: "Te respondo en menos de 24 h" (solo si es real).
- **Capturas:** `02-ficha-escritorio.png` (B), `03-ficha-celular.png` (B).

### ALTA 3 · Los productos aparecen muy abajo en la página de inicio
- **Dónde:** página de inicio, orden de las secciones (escritorio y celular).
- **Qué pasa:** después de la portada vienen Misión, ¿Quién es Morita? y Materiales. La primera muestra de piezas ("Explora la colección") empieza a unos 3,700 px en escritorio (cuarta pantalla) y a unos 4,200 px en celular (quinta pantalla). Además, esa banda es una sola liga: las 8 fotos no muestran el nombre de la pieza ni abren su ficha.
- **Por qué afecta:** en celular muchas personas no bajan más allá de las primeras pantallas. Si no ven piezas pronto, se van sin haberlas visto. Mostrar productos temprano es la forma más directa de despertar interés.
- **Recomendación** (sin cambiar el estilo "Lámina"):
  - Mover la banda gris "Explora la colección" justo **después de la Misión** (o después de la portada), y dejar Materiales más abajo, cerca de Servicios.
  - Que cada foto de la banda abra **su pieza** en la galería (por ejemplo `galeria.html#pez-abisal`). Así la curiosidad lleva directo a la ficha.
- **Captura:** `01-inicio-escritorio-recorrido.png` (3 y 4).

### ALTA 4 · Talleres y piezas personalizadas: falta información para animarse a agendar
- **Dónde:** Servicios y Agenda (escritorio y celular).
- **Qué pasa:** "Crea tu propia joya" y "Pieza personalizada" se explican en una o dos líneas y llevan a la misma agenda, titulada "Agenda una reunión". No se dice cuánto cuesta, cuánto dura, dónde es (ciudad o dirección aproximada), para cuántas personas es, qué pieza te llevas ni si hay que saber algo antes.
- **Por qué afecta:** reservar tiempo sin saber el costo ni el lugar da desconfianza: la gente prefiere no agendar o escribir para preguntar, lo que alarga la venta. Además, "una reunión" suena a trámite y no a una experiencia.
- **Recomendación:**
  - Debajo de cada servicio, una línea con datos clave en el estilo de etiquetas de la marca. Por ejemplo, para el taller: *Duración · Lugar · Personas · Precio · Te llevas tu pieza*.
  - Cambiar el título por algo como "Agenda tu taller o tu cita de diseño" y que cada botón "Agendar" diga a qué lleva ("Agendar taller", "Agendar cita de diseño").
  - Si Google Calendar lo permite, usar **dos tipos de cita** (taller y personalizada) para que la persona elija sin dudar.
  - Considerar **tarjeta de regalo del taller**: los talleres creativos se regalan mucho, sobre todo en temporada de regalos (diciembre). Pregunta para Andrea.
- **Capturas:** `01-inicio-escritorio-recorrido.png` (5), `06-agenda-celular.png` (A).

### MEDIA 5 · La agenda en el celular: ventana muy alta y el plan B queda escondido
- **Dónde:** Agenda, celular.
- **Qué pasa:** la agenda ocupa una ventana de 900 px de alto (más que la pantalla). El enlace "Abrir la agenda en otra pestaña" está debajo de esa ventana, en letra pequeña. Al deslizar el dedo dentro de una ventana así, a veces se mueve la agenda y no la página, y uno se siente "atrapado".
- **Recomendación:** poner **arriba** de la agenda un botón visible "Ver horarios disponibles" que abra la agenda completa de Google (en el celular funciona mejor a pantalla completa), y dejar la ventana integrada solo en escritorio, o hacerla más baja en el celular.
- **Captura:** `06-agenda-celular.png` (B).

### MEDIA 6 · El menú no tiene accesos directos a Talleres/Agenda ni a Contacto
- **Dónde:** menú (escritorio y celular).
- **Qué pasa:** el menú tiene Misión, Quién es Morita, Materiales, Servicios y Explorar piezas. Quien llega a reservar un taller o a buscar cómo escribir no tiene un acceso directo, y "Misión" es lo que menos ayuda a decidir.
- **Recomendación:** dejar *Quién es Morita · Talleres · Personalizadas (o Servicios) · Contacto* + el botón "Explorar piezas". La Misión se sigue viendo al bajar; no necesita lugar en el menú.
- **Captura:** `07-menu-celular.png`.

### MEDIA 7 · La portada no dice qué hace especial a Morita ni que hay talleres
- **Dónde:** portada (escritorio y celular); Misión.
- **Qué pasa:** el texto principal es "Una marca de joyería actual sin importar el año". Es bonito, pero no dice que las piezas son **hechas a mano por Andrea en plata 925 y latón**, que son piezas únicas o que se pueden tomar talleres. La sección Misión repite casi la misma frase.
- **Por qué afecta:** en los primeros segundos, la gente decide si se queda. Una línea concreta ("qué es y por qué es diferente") ayuda a que se quede y explore.
- **Recomendación:** mantener la frase y agregar debajo una línea pequeña, por ejemplo: *"Joyería hecha a mano en plata 925 y latón · Talleres para crear tu propia joya"*. En la Misión, sustituir la frase repetida de la izquierda por otra cosa útil (por ejemplo la ciudad o "Hecho a mano desde 20XX", si Andrea lo confirma).
- **Captura:** `08-portada-celular.png`, `01-inicio-escritorio-recorrido.png` (2).

### MEDIA 8 · "Muy pronto" en Hecho en taller resta confianza
- **Dónde:** "Hecho en taller", al final de Servicios.
- **Qué pasa:** el espacio dice "Muy pronto compartiremos aquí las piezas creadas en nuestros talleres" y no tiene fotos.
- **Por qué afecta:** ver a otras personas haciendo su joya es la mejor prueba de que el taller vale la pena (prueba social). Un espacio vacío dice lo contrario: parece que todavía nadie lo ha tomado.
- **Recomendación:** mientras no haya fotos, **ocultar ese bloque** o sustituirlo por 3 o 4 fotos del proceso de Andrea en su taller (herramientas, manos, metal) con un enlace "Ver más en Instagram". En cuanto haya fotos, una frase breve de quien tomó el taller (con permiso) ayuda mucho.
- **Captura:** `01-inicio-escritorio-recorrido.png` (6).

### MEDIA 9 · Pocas razones para volver o compartir
- **Dónde:** todo el sitio.
- **Qué pasa:** no hay forma de dejar el correo para enterarse de piezas nuevas o fechas de taller. Las piezas no tienen enlace propio: si alguien quiere mandarle a otra persona "mira este collar", solo puede mandar la galería entera. Al compartir el enlace del sitio en WhatsApp o redes no aparece una foto de vista previa (faltan las etiquetas para eso).
- **Por qué afecta:** la mayoría de la gente no compra joyería en la primera visita. Lo que la hace volver es un recordatorio (lista de correo, Instagram) o que alguien le comparta una pieza. La joyería además se compra mucho para regalar, y eso implica compartir enlaces.
- **Recomendación:**
  - Enlace propio por pieza (`galeria.html#set-ondas`) y un botón "Compartir" en la ficha.
  - Agregar la imagen y el texto de vista previa para WhatsApp e Instagram (una foto de estudio bonita).
  - Pequeño bloque en Contacto: "Entérate de piezas nuevas y fechas de taller" con correo **o** un botón grande "Síguenos en Instagram", según lo que Andrea vaya a mantener.
  - En la ficha: flechas "pieza anterior / siguiente" o "también te puede gustar" para seguir explorando sin volver al muro.

### MEDIA 10 · Galería: el catálogo se siente repetido y en el celular un filtro queda cortado
- **Dónde:** galería, celular y escritorio.
- **Qué pasa:**
  - Con 11 piezas, el muro infinito las repite muchas veces. Con el filtro "Anillos" (3 piezas) se ven las mismas fotos una y otra vez en la misma pantalla. Eso hace que el catálogo parezca más pequeño de lo que es.
  - En el celular, el filtro "Accesorios" queda cortado en el borde ("A…") y no se nota que la barra se desliza.
  - En el celular, "Inicio" es solo una flecha "<" sin texto. El aviso "Arrastra para explorar" tapa la pieza del centro durante 6 segundos.
  - El contador de piezas se esconde en el celular.
- **Recomendación:** al filtrar, mostrar las piezas en una **cuadrícula simple** (sin repetir) o al menos indicar "3 anillos". Acortar la barra de filtros en el celular (por ejemplo "Todo · Collares · Aretes · Anillos · Más") o dejar ver que continúa. Mantener la palabra "Inicio" visible y que el aviso desaparezca al primer toque o tras 2 o 3 segundos.
- **Capturas:** `04-galeria-celular-controles.png`, `05-galeria-filtro-repite.png`.

### MEDIA 11 · Con teclado no se puede abrir una pieza
- **Dónde:** galería, escritorio.
- **Qué pasa:** el muro dice "usa las flechas para explorar", y la tecla Enter debería abrir la pieza del centro. Lo probé: la ficha se abre y **se cierra al instante**, porque el mismo Enter "presiona" el botón de cerrar. Además, cuando la ficha está cerrada, el tabulador pasa por sus botones invisibles (cerrar, Estudio, En uso, Consultar precio), y con la ficha abierta el tabulador se escapa a los controles de atrás.
- **Por qué afecta:** quien navega con teclado o lector de pantalla no puede ver ninguna ficha ni consultar precio (pauta de accesibilidad WCAG 2.1.1, uso con teclado).
- **Recomendación** (para quien programe): abrir la ficha con la tecla al soltarla (o evitar que el Enter llegue al botón de cerrar), ocultar la ficha cerrada del tabulador y mantener el foco dentro de la ficha mientras está abierta.

### BAJA 12 · Detalles de pulido
- **Enlaces "Agendar" y "Explorar piezas" en Servicios:** su área para tocar mide 36 px de alto. Lo recomendado es 44 px para el dedo. Basta con un poco más de espacio arriba y abajo.
- **"Volver arriba ↑" en el pie:** mide 16 px de alto; es difícil de tocar en el celular.
- **Etiqueta "Cuidado" en Materiales:** su color verde sobre el fondo oliva tiene un contraste de 3.7:1 en un tamaño muy pequeño (10.5 px). Lo recomendado para texto pequeño es 4.5:1. Se resuelve oscureciendo un poco ese verde.
- **Pie de página:** solo tiene correo e Instagram. Repetir ahí los accesos (Piezas, Talleres, Agenda) ayuda a quien llegó hasta el final y no sabe qué hacer.
- **Encabezados internos:** la portada no tiene un título de texto (el `h1` es la imagen del logo), y Materiales y Servicios usan subtítulos sin un título principal. A la vista no cambia nada, pero un buscador o un lector de pantalla entienden mejor la página con la estructura completa (se puede hacer con títulos ocultos para que no se vean).

## 4. Preguntas para Andrea

1. **Precios:** ¿quieres mostrar el precio de cada pieza, un rango ("desde $…") o prefieres que pregunten?
2. **Material y medidas por pieza:** ¿de qué está hecha cada una (plata 925, latón, piedra) y qué medidas tiene? Los nombres actuales siguen siendo provisionales.
3. **¿Cómo prefieres que te contacten para comprar?** ¿Usas WhatsApp de negocio? ¿Respondes mensajes directos en Instagram? ¿En cuánto tiempo sueles responder?
4. **Compra y entrega:** ¿haces envíos (a dónde y con qué costo)? ¿Cómo se paga? ¿Las piezas son únicas, hay existencias o se hacen sobre pedido y en cuánto tiempo?
5. **Talleres:** precio, duración, lugar (ciudad o dirección), cuántas personas, qué incluye y qué se lleva la persona. ¿Hay talleres en grupo o privados?
6. **Piezas personalizadas:** ¿desde cuánto cuestan, cuánto tardan y la primera cita tiene costo?
7. **Tarjeta de regalo:** ¿te gustaría vender el taller o una pieza como regalo?
8. **Fotos de talleres y testimonios:** ¿tienes fotos de talleres pasados o comentarios de clientas que podamos publicar (con su permiso)?
9. **Lista de correo:** ¿te gustaría avisar por correo de piezas nuevas y fechas de taller, o prefieres concentrar todo en Instagram?

## Capturas

- `01-inicio-escritorio-recorrido.png`: página de inicio completa en escritorio, con el recorrido marcado (1 a 6).
- `02-ficha-escritorio.png`: ficha de pieza en escritorio (falta información; solo correo).
- `03-ficha-celular.png`: ficha de pieza en el celular.
- `04-galeria-celular-controles.png`: galería en el celular ("<" sin texto, filtro cortado, aviso que tapa la pieza).
- `05-galeria-filtro-repite.png`: filtro "Anillos" en el celular, con las piezas repetidas.
- `06-agenda-celular.png`: Agenda en el celular tras tocar "Agendar".
- `07-menu-celular.png`: menú abierto en el celular.
- `08-portada-celular.png`: portada en el celular.
