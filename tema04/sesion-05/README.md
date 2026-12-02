# Sesión 05 · Spritesheets y coreografiado

Desarrollo de Recursos Animados para Web · Tema 4 (I)
Miércoles 2 de diciembre de 2026, 17:00 a 18:00

Abre cualquier `.html` directamente en el navegador. No hace falta instalar nada.

## ejercicios/

Cada carpeta tiene un `-start.html` para empezar y la solución con el mismo nombre sin `-start`. Intentadlo antes de mirar la solución.

| Carpeta | Qué se hace | Epígrafe |
|---|---|---|
| `ej08/` | Una pelota que bota con un spritesheet: primero en bucle con `steps()` en CSS, y después solo al pasar el ratón, con `setInterval` en JavaScript. La imagen está en `ej08/img/`: si la movéis, la pelota no se ve | 4.2 |
| `ej09/` | Una máquina de escribir: el mismo truco de `steps()`, pero destapando letras en vez de fotogramas | 4.2 |
| `ej10/` | Una lista que aparece escalonada: cada elemento lleva su orden en `--i` y el retraso se calcula con `calc()`. Al final, la versión con `sibling-index()` | 4.3 |
| `ej11/` | Cuatro tarjetas que entran una detrás de otra al pulsar un botón y salen al revés, más rápido, con `setTimeout` | 4.3 |

## demos/

| Archivo | Qué se ve | Epígrafe |
|---|---|---|
| `hero-css.html` | La cabecera de una web coreografiada solo con CSS: el titular línea a línea, después el texto, y el botón usable desde el principio | 4.3 |

## reto/

El reto de la semana. Las instrucciones están en [`reto/LEEME.md`](reto/LEEME.md).

| Archivo | Qué se hace | Epígrafe |
|---|---|---|
| `reto05-start.html` | Seis tarjetas que entran escalonadas y salen al revés y más rápido, con el orden decidido en CSS y una sola clase en JavaScript | 4.3 |

La solución es `reto05.html`. Inténtalo antes de mirarla.

Para probar el movimiento reducido sin tocar los ajustes del sistema, en Chrome: F12, Ctrl+Shift+P, escribe «reduced» y elige «Emulate CSS prefers-reduced-motion: reduce». Después recarga la página.
