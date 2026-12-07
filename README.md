# NEXORA — Lost Dimensions | Prototype 0.1

Juego de exploración y plataformas en 3D real mediante WebGL, con estética low poly + texturas pixeladas procedurales. Sin dependencias externas, sin cuentas, sin publicidad.

## Publicación en GitHub Pages
1. Descomprimir el ZIP.
2. Crear un repositorio público `nexora-lost-dimensions` sin README inicial.
3. Subir `index.html`, `style.css`, `game.js` y este README a la raíz.
4. Confirmar cambios. En Settings > Pages, seleccionar Deploy from a branch > main > / (root) > Save.
5. Abrir la URL que GitHub muestra en Settings > Pages cuando se complete el despliegue.

## Cómo jugar
Recupera tres núcleos, activa el mecanismo para restaurar el puente y llega al portal. En el tercer sector también debes desactivar los guardianes. Puedes reintentar sin límite. El progreso desbloqueado se conserva localmente cuando el navegador permite localStorage.

- PC: WASD o flechas para moverte, espacio para saltar, F para el pulso ficticio de energía, E para activar mecanismos, Q/R para girar la cámara.
- Móvil: joystick, botones de salto/pulso/activar, botones de cámara o arrastrar sobre el escenario.
- Usa el botón de zoom para cambiar la vista.
- Los sectores desbloqueados se seleccionan desde el menú.

## Estado y pruebas
Prototipo con tres sectores, geometría y texturas procedurales, física de plataformas básica, guardianes de energía, sonido sintetizado, puntos de control y guardado local de desbloqueos. Se verificó la sintaxis y se ejecutaron pruebas de lógica en Node.js con DOM y WebGL simulados: movimiento, salto, mecanismo, nueve núcleos, guardianes, final de los tres sectores y escritura de guardado. No se verificó el renderizado real ni la experiencia táctil: el navegador del entorno de prueba bloqueó la navegación y no completó la prueba alternativa. No se garantiza rendimiento o compatibilidad hasta probarlo en dispositivos reales. Todavía no incluye interiores, escalada libre, inventario, vehículos, jefes completos ni campaña extensa.
