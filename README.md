# Olivar de la Sierra · Práctica UD3 (accesibilidad de una tienda online)

Nombre y apellidos: Alba Serrano Viso

## Enlaces

- Repositorio: https://github.com/albservis21-bot/practica-pagina-accesible.git
- Página publicada (GitHub Pages): https://albservis21-bot.github.io/practica-pagina-accesible/

## 1. Las 15 mejoras

Rellena una fila por cada mejora que apliques. En «Dónde» indica el fichero y el elemento (por ejemplo, `index.html`, etiqueta `<html>`). En «Por qué» explica el problema y a qué usuarios afecta, con tus palabras.

| Nº | Dónde | Qué he cambiado | Criterio WCAG (nº y nivel) | Por qué (problema y a quién ayuda) |
|----|-------|-----------------|----------------------------|-------------------------------------|
| 1 | index.html, etiqueta <html> | Añadido lang="es" | 3.1.1 Idioma de la página (A) | Sin idioma, el lector de pantalla puede leer el español con la pronunciación de otro idioma. Ayuda a personas ciegas o con baja visión, y al traductor automático |

| 2 | index.html, etiqueta <title> | De «Document» a «Olivar de la Sierra» | 2.4.2 Titulado de páginas (A) | El título es lo primero que se oye al abrir la página y lo que sale en pestañas e historial. Ayuda a quien usa lector de pantalla o tiene muchas pestañas abiertas |

| 3 | index.html, etiqueta <img> del logotipo y de los 3 productos | Las fotos de producto no tenían alt y el logo tenía alt="logo.png". Ahora describen la botella y el logo | 1.1.1 Contenido no textual (A) | Un lector de pantalla leía el nombre del fichero o nada. Ayuda a personas ciegas y a quien tiene las imágenes desactivadas o conexión lenta |

| 4 | index.html | Cambiados los <div> por <header>, <nav>,<main> y <footer> | 1.3.1 Información y relaciones (A); 2.4.1 Saltar bloques (A) | Los lectores de pantalla permiten saltar entre regiones. Antes toda la página era un bloque sin esquema |

| 5 | index.html, títulos | El título principal era un <div> y ahora <h1>. Las secciones eran <h4> y ahora <h2>; los nombres de producto, <h3>. El CSS mantiene el mismo aspecto | 1.3.1 Información y relaciones (A); 2.4.6 Encabezados y etiquetas (AA) | Quien navega por encabezados entiende el esquema de la página sin verla |

| 6 | index.html y estilos.css | Enlace «Saltar al contenido principal» que solo se ve al recibir el foco y lleva a <main id="contenido"> | 2.4.1 Saltar bloques (A) | Quien usa teclado no tiene que pasar por el logo y el menú en cada página |

| 7 | index.html, párrafo del hero y enlaces «Más información» | «haz clic aquí» pasa a «catálogo completo de aceites». Los tres «Más información» llevan texto oculto «sobre <producto>» (clase .solo-lectores) | 2.4.4 Propósito de los enlaces en contexto (A) | En la lista de enlaces del lector de pantalla, «haz clic aquí» o tres «Más información» iguales no dicen nada |

| 8 | estilos.css | Colores más oscuros del mismo tono: texto #999 → #595959 (7:1), enlaces #8FA33F → #566614 (6,3:1), precio #E0A43A → #8A5A00 (5,9:1), texto del botón blanco → #2B3318 sobre el amarillo (7,3:1), pie #888 → #595959, borde de campos #ccc → #767676 (4,5:1) | 1.4.3 Contraste mínimo (AA); 1.4.11 Contraste no textual (AA) | Con el contraste original (entre 1,6:1 y 3,2:1) leían mal las personas con baja visión, daltonismo o con sol en la pantalla |

| 9 | estilos.css, regla *:focus | eliminado outline: none y definido :focus-visible con contorno de 3 px | 2.4.7 Foco visible (AA) | Quien navega con Tab necesita ver dónde está y sin contorno se perdía |

| 10 | index.html, etiqueta <meta name="viewport"> | Quitados maximum-scale=1 y user-scalable=no | 1.4.4 Cambio de tamaño del texto (AA) | Bloqueaban el zoom en móviles. Ayuda a personas con baja visión |

| 11 | estilos.css : .cabecera, .principal, .productos, .producto, .formulario, .hero__texto y @media (max-width: 700px) | Anchos fijos de 1000/320/520 px sustituidos por anchos flexibles (min(1000px, 100% - 32px), flex-wrap,max-width). En pantallas estrechas el texto del hero va debajo de la foto | 1.4.10 Reflujo (AA) | Al ampliar al 400 % o en un móvil de 320 px había que desplazarse en horizontal y ahora no | 

| 12 | index.html, tabla de envíos | Celdas de cabecera pasan de <td> a <th scope="col">; primera columna <th scope="row">; añadidos <thead>, <tbody> y un <caption> oculto visualmente | 1.3.1 Información y relaciones (A) | El lector de pantalla puede decir «Canarias, Precio: 12,90 €» en lugar de leer números sueltos |

| 13 | index.html, botones script.js |  Los <div onclick> pasan a <button>. El de enviar es type="submit" y el formulario se gestiona con el evento submit. Los de «Añadir al carrito» incluyen el nombre del producto en texto oculto | 2.1.1 Teclado (A); 4.1.2 Nombre, función, valor (A) | Un <div> no recibía el foco ni respondía a Enter/Espacio. Ayuda a quien usa teclado o lector de pantalla |

| 14 | index.html, el formulario | Cada campo tiene <label for> visible (se quitaron los `placeholder` que hacían de etiqueta) | 1.3.1 Información y relaciones (A); 3.3.2 Etiquetas o instrucciones (A); 4.1.2 (A) | El placeholder desaparece al escribir y no se anuncia siempre como nombre. Ayuda a lectores de pantalla, a quien tiene dificultades de memoria y a quien hace clic en la etiqueta para enfocar el campo |

| 15 | | | | |


## 2. Retos extra (opcional)

| Reto | Qué he hecho | Criterio WCAG | Por qué |
|------|--------------|---------------|---------|
| A | El banner que se desplaza tiene un botón «Pausar animación / Reanudar animación» (al pausar muestra el texto completo y estático) y se detiene solo si el sistema tiene prefers-reduced-motion | 2.2.2 Poner en pausa, detener, ocultar (A) | Un texto en movimiento difícil de leer o que distrae perjudica a personas con dislexia, déficit de atención o trastornos vestibulares |

| B | | | |

## 3. Auditoría automática (antes y después)

Herramienta utilizada (axe DevTools, WAVE o Lighthouse): Lighthouse

- Resultado **antes** de mis cambios (nº de errores o puntuación):

Accesibilidad 58/100. Fallos detectados: imágenes sin atributo alt, user-scalable="no" en el viewport, sin landmark <main>, etc.

- Resultado **después** de mis cambios:

0 reglas incumplidas. HTML sin errores en html-validate

- Problemas que la herramienta **no** detectó y que encontraste tú (indica cuáles y cómo los encontraste):

título «Document» (la herramienta solo avisa de título vacío), alt="logo.png" (existe pero no sirve), «haz clic aquí» y tres «Más información» iguales, outline: none global, `<div onclick>` sin teclado, anchos fijos que impiden el reflujo, campos sin etiqueta real (solo placeholder), banner animado sin pausa y error de formulario solo con color

## 4. Pruebas manuales

(Marca con una X lo que has comprobado y anota qué has visto.)

- [X] Recorrer la página solo con el teclado (Tab, Mayús+Tab, Enter y Espacio): 

La regla *:focus { outline: none; } quita el contorno de todo. Pulsas Tab, el foco avanza, pero no ves dónde está en ningún momento.
Sin enlace de salto. Para llegar al contenido hay que pasar por el logo y los 4 enlaces del menú, en cada página.
«Añadir al carrito» y «Enviar mensaje» eran <div>, así que Tab los salta y no responden a Enter ni a Espacio.

- [X] Ampliar la página al 200 % y a 400 % (ancho equivalente de 320 px):

El contenido medía 1000 px fijos, y no se adaptaba al ancho de la ventana.
Al 400 % la cabecera seguía midiendo 1000 px, las tres tarjetas de producto se quedaban en fila y se salían y el formulario medía 520 px.
Había que desplazarse en horizontal y en vertical para leer una sola línea

- [X] Probar el formulario con errores (vacío y con un correo sin @):

Vacío: los campos Nombre y Correo se ponen con borde rojo y sale un alert() que dice solo «Hay errores en el formulario». No dice cuántos errores hay ni cuáles. Una persona daltónica puede no distinguir el borde rojo, y una persona ciega solo oye el aviso genérico.
Correo sin @: no da ningún error. El código solo comprueba que el campo no esté vacío.
Los campos solo tenían placeholder, que desaparece al escribir.
Con teclado no podías enviarlo, porque el botón era un <div>.

- [X] Escuchar la página con un lector de pantalla (Orca en Linux, NVDA en Windows) durante al menos un minuto:

Idioma: sin lang, el español se leía con la pronunciación del idioma por defecto del lector.
Título: «Document».
Logo: leía «logo.png».
Fotos de producto: sin alt, leía el nombre del fichero o ignoraba la imagen.
Estructura: sin cabecera, menú, contenido, pie ni <h1>. La lista de encabezados salía desordenada: las secciones eran h4 y los productos h2.
Lista de enlaces: «haz clic aquí» y «Más información» tres veces seguidas, sin decir sobre qué.
Botones: el lector leía «Añadir al carrito» como texto normal, sin avisar de que se puede pulsar.
Tabla: las celdas se leían sueltas, sin saber que «4,90 €» es el precio de la Península, porque no había cabeceras marcadas.

## 5. Reflexión

1. ¿Qué mejora crees que beneficia a más tipos de usuarios? Razónalo:

Probablemente el contraste y los textos alternativos/etiquetas: el contraste ayuda a baja visión, daltonismo y a cualquiera con reflejos; el teclado y los `<button>` ayudan además a personas con movilidad reducida y a quien usa lector de pantalla

2. ¿Por qué un `<div onclick="...">` no equivale a un `<button>`? Pon al menos tres diferencias:

Un `<div onclick>` no recibe el foco con Tab, no se activa con Enter ni Espacio, no tiene rol de «botón» para el lector de pantalla y no se puede usar como botón de envío de un formulario. Un `<button>` trae todo esto de serie

3. ¿Qué no puede detectar una herramienta automática y por qué sigue siendo necesaria la revisión manual?

Una herramienta no sabe si un `alt` es adecuado, si el título es útil, si un enlace se entiende, si el orden de lectura tiene sentido ni cómo se siente usar la página con teclado o lector de pantalla. Por eso hace falta revisión manual y pruebas con usuarios

4. ¿Qué nivel de conformidad WCAG (A, AA o AAA) crees que cumple ahora la página? ¿Qué más comprobarías para afirmarlo?

Creo que cumple AA en lo revisado (axe sin errores). Para afirmarlo comprobaría con lector de pantalla, ampliación de texto y espaciado (1.4.12), contraste de los estados hover y foco, y revisaría todos los criterios AA de WCAG 2.2 uno a uno