# Christmas-Present

Regalo interactivo de Navidad: **Nicole & Gabriel — 2026 Wrapped**.

## Base del proyecto

`index.html` es la base del proyecto, importada del archivo original sin modificaciones. Incluye la estructura, los estilos y la interacción en un solo archivo, con contenido de ejemplo listo para personalizar.

## Abrir el proyecto

Abre `index.html` en un navegador. No requiere instalación de dependencias ni compilación. También puedes usar Live Server en VS Code para ver los cambios mientras editas.

## Personalizar el contenido

Busca `const WRAPPED_DATA` dentro de `index.html`. Ese bloque reúne los nombres, títulos, cifras, momentos favoritos, banda sonora, premios, recuerdos de cada mes, postales, carta y mensaje final.

- Sustituye los textos entre corchetes y las cifras de ejemplo con la información del regalo.
- Guarda las fotos en una carpeta `assets/` y usa rutas relativas, por ejemplo `./assets/enero.jpg`, en los campos `photo`.
- Completa los campos `alt` con descripciones de las fotos.
- Los campos de imagen vacíos muestran las ilustraciones de la base. La banda sonora tiene una vista previa visual mientras `audio.src` esté vacío.
- Los comentarios junto a los datos indican las proporciones de imagen y las longitudes de texto recomendadas.

Para modificar el diseño, edita el bloque `<style>`. La lógica de navegación e interacción está después de `WRAPPED_DATA`.
