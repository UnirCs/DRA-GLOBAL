# Reto de la sesión 5 · Una rejilla coreografiada

Tema 4 (I) · Coreografiado (4.3)

Abre `reto05-start.html`. Hay un botón y seis tarjetas que están siempre a la vista. Tu trabajo es coreografiarlas.

## Qué tiene que pasar

1. Al cargar, las tarjetas no se ven.
2. Al pulsar el botón, entran una detrás de otra, en orden de lectura (de la 01 a la 06).
3. Al volver a pulsar, salen en orden inverso (de la 06 a la 01) y más rápido de lo que entraron.
4. El texto del botón cambia entre «Mostrar proyectos» y «Ocultar proyectos».
5. Con la opción de reducir movimiento activada en el sistema, aparecen y desaparecen todas a la vez, sin desplazarse.

## Condiciones

- El orden y los tiempos los decide el CSS. En JavaScript solo se pone y se quita una clase, sin `setTimeout`.
- Cada tarjeta lleva su número de orden en una custom property (`--i`), como en el ej10.
- Los escalones van en variables, para poder cambiarlos en un solo sitio.
- Elige la duración y la curva con las tablas del Tema 3: no entra igual que sale.

## Pistas

- `transition-delay` acepta `calc()`, igual que `animation-delay`.
- Cuando un elemento cambia de estado, la transición que se aplica es la del estado al que llega. Por eso la transición de la salida se escribe en `.tarjeta` y la de la entrada en `.rejilla.visible .tarjeta`.
- Para invertir el orden: si la última tarjeta tiene el índice 5, a cada una le toca esperar `5 - var(--i)` escalones.

## Para subir al foro

Tu archivo, o una captura del CSS, y dos frases: qué escalón has elegido para la entrada y cuál para la salida, y por qué.

## Extra (opcional)

Dibuja tu propio spritesheet en [Piskel](https://www.piskelapp.com/), expórtalo como PNG y anímalo con `steps()`, como en el ej08.

La solución está en `reto05.html`. Inténtalo antes de mirarla.
