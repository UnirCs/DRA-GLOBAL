# Reto de la sesión 6 · Vuestra card, de lista a detalle

Tema 4 (II) · View Transitions (4.4)

Coge la card de la Actividad 1, o cualquier lista de tarjetas que tengas hecha. Al pulsar una, se tiene que abrir en grande, y la imagen tiene que viajar de la tarjeta a la vista de detalle.

## Qué tiene que pasar

1. Al pulsar una tarjeta, el cambio a la vista de detalle se hace con `document.startViewTransition()`.
2. La imagen de la tarjeta pulsada viaja hasta la imagen grande del detalle.
3. Al cerrar, la imagen vuelve a su tarjeta.
4. En un navegador que no conozca la API, el detalle se abre y se cierra igual, sin animación.
5. Con la opción de reducir movimiento activada en el sistema, la vista cambia sin moverse.

## Condiciones

- La imagen viaja porque tiene un `view-transition-name`, no con keyframes.
- En cada momento, solo un elemento visible puede llevar ese nombre.
- Elige la duración y la curva del viaje con las tablas del Tema 3.

## Pistas

- ej13 hace exactamente esto con cuatro tarjetas de colores. Mira cómo está escrita la función `cambiarConTransicion` y úsala de modelo.
- Si en la consola aparece «Unexpected duplicate view-transition-name», hay dos elementos visibles con el mismo nombre. Quítale el nombre a la imagen de la vez anterior antes de ponérselo a la nueva, como en el paso 3 de ej13.
- Revisa los espacios en los selectores: `.detalle .foto` (la foto que está dentro del detalle) no es lo mismo que `.detalle.foto` (un elemento con las dos clases).
- La duración y la curva del viaje se cambian en `::view-transition-group(el-nombre-que-hayas-puesto)`.

## Para subir al foro

En el hilo de la sesión 6: tu archivo, o un GIF o vídeo corto del resultado, y una frase sobre qué duración y qué curva has elegido para el viaje y por qué.
