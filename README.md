# Portal de análisis comercial

Portal web estático servido con Nginx en Docker, con reporte de demanda y modelo de clasificación didáctico.

## Ejecutar el portal
```bash
docker build -t portal-analisis:1.0 .
docker run -d --name portal1 -p 8081:80 portal-analisis:1.0
docker run -d --name portal2 -p 8082:80 portal-analisis:1.0
```
Abrir http://localhost:8081 y http://localhost:8082.

## Contenido
- `index.html`, `Dockerfile`: portal y su imagen.
- `arquitectura.md`: esquema de traslado a un clúster.
- `ventas_original.csv`, `ventas_limpias.csv`: datos sintéticos.
- `reporte.png`: reporte con indicadores y gráficas.
- `modelo.ipynb`: comparación de clasificadores (datos didácticos, no representan desempeño real).
