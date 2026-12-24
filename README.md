# Generador de Letras de Canciones

Un generador de letras de canciones para jugar un rato: elegís género, ánimo y tema, y te compone una letra al instante.

**Demo:** https://famatias.github.io/Genera-letra-de-canciones/

## Cómo funciona

- **Sin llave (demo):** la letra se arma en tu navegador con plantillas y rimas locales según el género (rock, balada, cumbia, rap, folclore, pop), el ánimo y el tema que escribas. Cada vez sale distinta. También hay canciones de ejemplo que se cargan con un toque para ver el formato.
- **Con tu llave de Gemini:** si pegás tu propia llave (gratis en Google AI Studio), la letra la escribe la IA (`gemini-2.5-flash`) y la página llama directo a Google.

Como en mis otras herramientas con IA, la llave es de cada uno: queda solo en el `localStorage` de tu navegador, no pasa por ningún servidor mío y se puede borrar cuando quieras. La letra resultante se puede copiar con un botón.

## Tecnologías

Un único `index.html` con HTML, CSS y JavaScript vanilla. Sin registro ni backend.

## Estado

Publicado y funcionando en los dos modos. El modo demo no depende de ningún servicio externo.
