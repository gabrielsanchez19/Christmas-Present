# Christmas-Present

Regalo interactivo de Navidad: **Nicole & Gabriel — 2026 Wrapped**.

## Base del proyecto

`index.html` es la base del proyecto, importada del archivo original y personalizada con nuestros textos y fotos. Incluye la estructura, los estilos y la interacción en un solo archivo; las secciones pendientes conservan contenido de ejemplo.

## Abrir el proyecto

Abre `index.html` en un navegador. No requiere instalación de dependencias ni compilación. También puedes usar Live Server en VS Code para ver los cambios mientras editas.

## Personalizar el contenido

Busca `const WRAPPED_DATA` dentro de `index.html`. Ese bloque reúne los nombres, títulos, cifras, momentos favoritos, banda sonora, premios, recuerdos de cada mes, carta y mensaje final. El timeline lleva directamente a la carta.

- Sustituye los textos entre corchetes y las cifras de ejemplo con la información del regalo.
- Guarda cada foto nueva en `assets/fotos/` con un nombre descriptivo en minúsculas, sin espacios ni acentos y con palabras separadas por guiones; por ejemplo, `portada-nicole-gabriel.jpg`. Conserva los archivos originales fuera del repo.
- Usa rutas relativas, por ejemplo `./assets/fotos/portada-nicole-gabriel.jpg`, en los campos `photo`. Para los momentos favoritos, añade el orden al nombre: `momento-01-picnic-certificacion-maestra-nicole.jpg`.
- Completa los campos `alt` con descripciones de las fotos.
- Los campos de imagen vacíos muestran las ilustraciones de la base. La banda sonora tiene una vista previa visual mientras `audio.src` esté vacío.
- Los comentarios junto a los datos indican las proporciones de imagen y las longitudes de texto recomendadas.

Para modificar el diseño, edita el bloque `<style>`. La lógica de navegación e interacción está después de `WRAPPED_DATA`.

## Música del regalo

El archivo compartido de **Time in a Bottle — Jim Croce** está en `assets/audio/time-in-a-bottle-jim-croce.mp3`; su carátula está en `assets/fotos/album-jim-croce-you-dont-mess-around-with-jim.jpg`.

La canción comienza al tocar **Abrir regalo**, al 40 % de volumen, y continúa en bucle al navegar por las secciones. La cabecera permite pausar, reanudar y silenciar; la sección **Nuestra banda sonora** comparte el mismo reproductor. Si el navegador bloquea el inicio, se puede pulsar reproducir. **Volver a vivir 2026** pausa la canción y la devuelve al comienzo para la próxima apertura.
