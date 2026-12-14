# MavyStar — página oficial

Página estática para GitHub Pages. No necesita servidor.

## Qué cambiar y dónde (todo en `index.html`, bloque `CONFIG` al inicio del script)
- `links`: enlaces de Stripchat (afiliado Stripcash), MyClub, redes y otras salas. Hoy son genéricos.
- `saludo`: ruta del audio de bienvenida (ej. `media/saludo.mp3`). Vacío = no suena.
- `horario`: hora de inicio y fin de sus transmisiones en hora de Colombia.
- `eventos`: shows especiales (fecha, texto, horas en UTC). Al terminar, desaparecen solos.
- `momentos`: qué clips salen como historias.

## Fotos y videos
Todo está en `media/`. Para cambiar una foto, reemplaza el archivo con el mismo nombre.

## Publicar
GitHub Pages: Settings → Pages → "Deploy from a branch" → rama `main`, carpeta `/ (root)`.
La página queda en https://mavystar.github.io/
