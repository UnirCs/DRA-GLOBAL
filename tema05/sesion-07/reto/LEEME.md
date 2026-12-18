# Reto de la sesión 7 · La tarjeta que se levanta

Tema 5 (I) · Sombras (5.3) y transformaciones 3D (5.4)

Abre `reto07-start.html`, o coge la card de la Actividad 1. Hay una tarjeta quieta, con una sombra de nivel 1. Tu trabajo es que se levante.

## Qué tiene que pasar

1. Al pasar el ratón, o al llegar con el tabulador, la sombra pasa del nivel 1 al nivel 3.
2. A la vez, la tarjeta se inclina un poco en 3D y se acerca.
3. Al quitar el ratón o el foco, vuelve a su sitio.
4. Con la opción de reducir movimiento activada en el sistema, solo cambia la sombra.

## Condiciones

- La inclinación y el acercamiento se hacen con `rotateX`, `rotateY` y `translateZ`.
- La perspectiva va en el contenedor, no en la tarjeta.
- La transición va en el estado base, no en el hover.
- El estado se activa con `:hover` y con `:focus-visible`.

## Pistas

- Los niveles de sombra son los de la Tabla 1 del tema, los mismos del ej14.
- Si giras la tarjeta y parece que solo se estrecha, te falta la perspectiva. Es lo que vimos en el paso 3 del ej15.
- Ángulos pequeños: con unos pocos grados basta para que se note.

## Para subir al foro

En el hilo de la sesión 7: tu archivo, o un GIF o vídeo corto del resultado, y una frase sobre qué perspectiva y qué ángulos has elegido y por qué.

La solución está en `reto07.html`. Inténtalo antes de mirarla.
