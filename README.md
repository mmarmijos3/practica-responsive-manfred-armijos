# La Taberna del Dado

Sitio web responsive de una tienda ficticia de juegos de mesa, cartas y accesorios de rol,
desarrollado para la **Práctica de Laboratorio N.° 4 — Diseño responsive de una página web**
de la asignatura Fundamentos de Sistemas Web (NRC 32802), Universidad de las Fuerzas Armadas ESPE.

- **Temática:** tienda de juegos de mesa y rol con mesas abiertas para jugar.
- **Repositorio:** https://github.com/mmarmijos3/practica-responsive-manfred-armijos
- **Sitio publicado:** https://mmarmijos3.github.io/practica-responsive-manfred-armijos/

## Descripción
La página presenta la tienda, su catálogo de productos, las noches de partidas abiertas,
preguntas frecuentes y los medios de contacto. Se adapta a computadoras, tabletas y teléfonos
móviles mediante Flexbox y media queries, con enfoque *mobile-first*.

## Secciones
| Sección | Etiquetas principales |
|---|---|
| Encabezado con portada y menú | `header`, `nav`, `h1`, `a` |
| Sobre la tienda | `section`, `img`, `h2`, `p`, `a` |
| Productos (3) | `section`, `article`, `img`, `h3` |
| Reto 1: Noches de partidas | `section`, `article` |
| Reto 2: Preguntas frecuentes | `section`, `details`, `summary` |
| Contactos | `section`, `address`, enlaces `mailto:`, `tel:` y Google Maps |
| Pie de página | `footer` |

## Diseño responsive
| Dispositivo | Ancho | Adaptación |
|---|---|---|
| Teléfono móvil | menos de 768 px | Una columna, menú desplegable, botones a lo ancho |
| Tableta | 768 px a 1023 px | Productos y preguntas en dos columnas, contactos en tres |
| Computadora | 1024 px o más | Menú horizontal, sección descriptiva en dos columnas, tarjetas en fila |

## Tecnologías
- HTML5 semántico y CSS3 (hoja externa `css/styles.css`, sin frameworks).
- Flexbox y media queries (`@media`).
- Google Fonts: Cinzel (títulos) y Lato (texto).
- Git y GitHub (control de versiones y GitHub Pages).

## Estructura
```
index.html
css/styles.css
imagenes/portada/     imagen principal
imagenes/productos/   productos y sección descriptiva
imagenes/iconos/      iconos SVG de contacto, redes y eventos
README.md
```

## Autor
Manfred Mario Armijos Legarda — Ingeniería en Tecnologías de la Información, ESPE, nivel 4.
