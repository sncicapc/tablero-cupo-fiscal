# Distribución de cupo fiscal · APC-Colombia

Tablero interactivo de los recursos de Cooperación Internacional financiera no reembolsable distribuidos a entidades del orden nacional mediante el cupo fiscal.

- `index.html`: el tablero (HTML, CSS y JavaScript, sin dependencias).
- `datos.js`: los datos que lee el tablero. Se genera con `scripts/depurar_base.py` a partir de la matriz de cupo fiscal; no se edita a mano.

## Actualizar

1. Ejecutar `python scripts/depurar_base.py` en la carpeta del proyecto.
2. Subir a este repositorio el `datos.js` nuevo (y `index.html` si cambió).
3. Netlify publica automáticamente cada cambio en la rama `main`.
