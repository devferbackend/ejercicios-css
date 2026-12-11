# El Santo Grial de los layouts

En este último ejercicio de flexbox vas a recrear un diseño de página web increíblemente común. Es tan común que muchas veces se le llama el layout del [Santo Grial](https://www.google.com/search?q=holy+grail+layout&tbm=isch&sclient=img) (*Holy Grail*)... y con flexbox es bastante fácil de lograr.

Igual que en el ejercicio anterior, te dejamos un poco más de trabajo.

### Pistas
- Tendrás que cambiar `flex-direction` para empujar el pie de página hacia abajo.
- Tendrás que agregar algunos divs como contenedores para que todo quede bien alineado.
- `flex-wrap` te ayudará a alinear correctamente las tarjetas.
- Asegúrate de definir cuánto espacio deben ocupar las tarjetas para que `flex-wrap` funcione como se espera.

## Resultado esperado

![resultado esperado](./desired-outcome.png)

La cantidad de tarjetas por fila en esa sección cambiará según el ancho de tu pantalla, así que no te estreses por lograr _exactamente_ una cuadrícula de 2x3 o de 3x2.

En una pantalla más pequeña se verá así:

![más pequeña](./desired-outcome-smaller.png)

Nota: si tu sistema operativo no tiene instalada una fuente con emojis, los emojis pueden aparecer como uno o varios símbolos de texto (por ejemplo, &#9734;&#9794;). Esto no afecta el ejercicio y puedes ignorarlo.

### Autoevaluación
- El texto del encabezado tiene un tamaño de 32px y un grosor (`font-weight`) de 900.
- El texto del encabezado está centrado verticalmente y a 16px del borde de la pantalla.
- El pie de página está empujado hasta la parte inferior de la pantalla (el pie de página puede quedar _debajo_ del borde inferior de la pantalla si el contenido de la sección de tarjetas se desborda y/o si tu pantalla es más baja).
- El texto del pie de página está centrado horizontal y verticalmente.
- La barra lateral y las tarjetas ocupan todo el espacio disponible arriba del pie de página.
- La barra lateral mide 300px de ancho (y no se encoge).
- Los enlaces de la barra lateral tienen un tamaño de 24px, son blancos y no tienen subrayado (`text-decoration`).
- La barra lateral tiene 16px de `padding`.
- Hay 48px de `padding` alrededor de la sección de tarjetas.
- Las tarjetas están acomodadas en horizontal, pero saltan a varias líneas cuando se quedan sin espacio en la página.
