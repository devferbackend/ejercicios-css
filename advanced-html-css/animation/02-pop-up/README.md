# Ventana emergente

En este ejercicio ya preparamos un cuadro de diálogo emergente (*pop-up*) sencillo. ¡Ya funciona! Abre `index.html` y pruébalo.

No necesitas preocuparte por la funcionalidad; solo escribimos un poco de JavaScript que agrega y quita la clase `.show` a la ventana emergente y al fondo oscuro (*backdrop*). Tu tarea es hacer que se _mueva_, como en la imagen del resultado esperado.

### Pistas
- "Modal" es otra forma de decirle a una ventana emergente.
- En el código que te damos, la ventana emergente ya está en su posición final. Tendrás que cambiar su posición inicial y luego usar una transición para regresarla al centro.
- Mientras trabajas, quizá te convenga cambiar la opacidad inicial de 0% a algo como 20%, para ver fácilmente de dónde viene antes de hacer clic en el botón.
- No le des demasiadas vueltas... puede parecer complicado, pero solo requiere unas cuantas líneas de código.

## Resultado esperado

![resultado](./desired-outcome.gif)

### Autoevaluación

- La ventana emergente se desliza hacia abajo hasta su posición cuando haces clic en el botón para abrirla, y se desliza de regreso hacia arriba cuando haces clic en "Cerrar modal".
- La opacidad aparece y desaparece de forma suave al abrir y cerrar el modal.
