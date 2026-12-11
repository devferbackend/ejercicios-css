# Maqueta del Santo Grial con Grid

Ahora que hiciste responsivo tu layout del Santo Grial, vamos a divertirnos haciéndolo un poco más complejo y agregándole algunas funciones. Puede que te resulte más difícil de lo que esperabas. Incluso podrías sentir la tentación de usar Flexbox. Pero para efectos de esta práctica, intenta recrear toda esta maqueta usando solo Grid. ¡Siéntete libre de agregar tu propio contenido de relleno o tus propios estilos!

### Pistas
- En este ejercicio tendrás que agregar algunos bloques de declaraciones de CSS al archivo `style.css`. Revisa el HTML para ver qué selectores y combinadores puedes usar.
- Trabaja el layout una sección a la vez.
- No necesitas agregar ni cambiar nada en el HTML, pero te ayudará revisar las relaciones padre-hijo entre los elementos.
- Igual que con Flexbox, puedes centrar fácilmente un elemento convirtiéndolo en una cuadrícula.
- No te preocupes si el elemento que reserva el espacio de la imagen se estira al cambiar el tamaño de la ventana. Eso se verá en las lecciones de diseño responsivo.

## Resultado esperado

![resultado esperado](./desired-outcome.png)

Si usas las herramientas de la lección "Advanced Grid Properties", deberías lograr que las tarjetas de los artículos se acomoden automáticamente conforme se ajusta la ventana del navegador:

![resultado esperado estirado](./desired-outcome-stretched.png)

### Autoevaluación
- El elemento `.container` tiene dos columnas.
- La segunda columna de `.container` es 4 veces más grande que la primera.
- El elemento `.container` tiene una separación (`gap`) de 4px.
- El elemento `.header` tiene dos columnas.
- El `ul` dentro del elemento `.menu` contiene otra cuadrícula.
- El `ul` dentro del elemento `.nav` contiene otra cuadrícula.
- El elemento `.sidebar` tiene una separación de 50px.
- Los elementos de texto de `.sidebar` están centrados con grid.
- El elemento `.article` debe definir sus columnas usando `repeat` junto con `auto-fit` y `minmax`.
- Las columnas de `.article` deben tener un valor mínimo de 250px y un máximo de 1fr.
- El elemento `.article` tiene una separación de 15px.
- Los elementos `.card` dentro del contenedor `.article` tienen una altura de 200px.
- `.header` y `.footer` abarcan ambas columnas.
- `.sidebar` solo abarca la primera columna.
- `.nav` y `.article` solo abarcan la segunda columna.
