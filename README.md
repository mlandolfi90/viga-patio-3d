# Viga del patio 3D

Página con el modelo 3D de una viga de 14,1 m para techo liviano y sus planos en PDF.
Es un predimensionado: un ingeniero estructural debe revisarlo y firmarlo antes de fabricar.

- `index.html`: página y modelo
- `img/`: fotos de fondo
- `img/galeria/`: imágenes y hojas de los PDF en WebP, para verlas en la página
- `pdf/`: planos para compartir

## Verla con Docker

    docker build -t viga-patio .
    docker run --rm -p 8080:80 viga-patio

Luego abre http://localhost:8080
