# Un estilo común de "modal"
Este es otro patrón muy común en la web. La solución es _sencilla_... pero puede que no sea evidente a primera vista. Tendrás que editar un poco el HTML para que todo quede donde debe.

### Una pista
Dependiendo de cómo lo resuelvas, puede que tengas que repasar la propiedad `flex-shrink` para evitar que un elemento flex se aplaste. Además, pon atención a la estructura del HTML; en particular, considera agregar un contenedor adicional que envuelva los divs del encabezado, el botón, el texto principal, cancelar y continuar, y considera mover el div del encabezado para que también envuelva al botón.

## Resultado esperado

![resultado esperado](./desired-outcome.png)

### Autoevaluación

- El ícono azul está alineado a la izquierda.
- Hay el mismo espacio a ambos lados del ícono (la separación entre el ícono y el borde de la tarjeta, y entre el ícono y el texto, es igual).
- Hay `padding` alrededor del borde del modal.
- El encabezado, el texto y los botones están alineados entre sí.
- El encabezado está en negritas y tiene un tamaño de letra un poco más grande que el texto.
- El botón de cerrar está alineado verticalmente con el encabezado y colocado en la esquina superior derecha de la tarjeta.
