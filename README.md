# U3 L2 · cGAN, FID y aumento sintético

Práctica de Deep Learning de la Unidad 3. El notebook de la entrega contiene los experimentos de generación condicional de imágenes, evaluación con FID y aumento de datos sintéticos.

## Contenido

- `U3_S6_Yael_Martinez.ipynb` contiene el notebook original de la entrega. Se puede abrir en Jupyter o Google Colab. Una GPU facilita ejecutar el entrenamiento.
- `data/fashion-mnist/` contiene las divisiones oficiales de Fashion-MNIST en formato IDX comprimido. El notebook también usa los descargadores de Keras y torchvision. [Fuente y licencia](https://github.com/zalandoresearch/fashion-mnist).
- `data/fruits-360/` contiene el subconjunto que usa el notebook. Hay 50 imágenes por clase y división para Apple Golden 1, Banana y Orange, con 300 imágenes en total. La celda original descarga ese subconjunto desde GitHub. [Fuente y licencia](https://github.com/Horea94/Fruit-Images-Dataset).
