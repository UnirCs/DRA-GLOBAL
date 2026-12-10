# Sesión 06 · View Transitions

Desarrollo de Recursos Animados para Web · Tema 4 (II)
Jueves 10 de diciembre de 2026, 20:00 a 21:00

Abre cualquier `.html` directamente en el navegador. No hace falta instalar nada. Para ver las transiciones necesitas un navegador que conozca la API: en uno que no la conozca, la página cambia igual, solo que sin animación.

Las dos figuras del epígrafe 4.4 están en la carpeta del tema: [`05.html`](../05.html) (Figura 15) y [`06.html`](../06.html) (Figura 17).

## ejercicios/

Cada carpeta tiene un `-start.html` para empezar y la solución con el mismo nombre sin `-start`. Los pasos están marcados con comentarios en el código. Intentadlo antes de mirar la solución.

| Carpeta | Qué se hace | Epígrafe |
|---|---|---|
| `ej12/` | Dos vistas que se cambian con un botón. Paso 1: el cambio dentro de `document.startViewTransition()`, con su fallback. Paso 2: la duración y la curva del fundido con `::view-transition-old(root)` y `::view-transition-new(root)`. Paso 3: movimiento reducido | 4.4 |
| `ej13/` | Cuatro tarjetas que abren una vista de detalle. La foto de la tarjeta pulsada viaja hasta la foto grande porque las dos se llaman igual (`view-transition-name: foto`), y solo una cada vez | 4.4 |

## reto/

El reto de la semana. Las instrucciones están en [`reto/LEEME.md`](reto/LEEME.md). No tiene archivo de partida: se hace sobre una card vuestra, y ej13 sirve de modelo.

Para probar el movimiento reducido sin tocar los ajustes del sistema, en Chrome: F12, Ctrl+Shift+P, escribe «reduced» y elige «Emulate CSS prefers-reduced-motion: reduce». Después recarga la página.
