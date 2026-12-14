# Reconocimiento de dígitos manuscritos con una red neuronal convolucional (CNN)

Red neuronal convolucional en Keras/TensorFlow que reconoce dígitos escritos a mano (0 al 9) en imágenes de 8×8 píxeles. Incluye un modelo base y una versión optimizada con técnicas de regularización.

Proyecto de la especialidad *Ciencia de Datos* de Talento Digital para Chile (2026).

![Curvas de aprendizaje del modelo optimizado](img/curvas_aprendizaje_optimizado.png)

## Datos

1.797 imágenes de dígitos (64 píxeles cada una) con su etiqueta, en clases balanceadas de 174 a 183 imágenes por dígito (`data/digitos_mnist_simple.xlsx`, dataset de apoyo del curso).

## Resultados

Evaluación en el conjunto de prueba (360 imágenes, 20% del total):

| Modelo | Accuracy | Loss | Épocas |
|---|---|---|---|
| CNN base | 98.61% | 0.0776 | 50 fijas |
| CNN optimizada | **99.44%** | **0.0190** | 70 (Early Stopping) |

- El modelo base cometió 5 errores en 360 imágenes. El más frecuente fue confundir el 8 con el 1.
- El modelo optimizado bajó a 2 errores y redujo la pérdida en un 75%.

![Matriz de confusión del modelo optimizado](img/matriz_confusion_optimizado.png)

## Qué incluye

1. **Preprocesamiento:** reshape a 8×8×1, normalización (división por 16), one-hot encoding y división estratificada 80/20.
2. **Modelo base:** Conv2D(32) → MaxPooling → Conv2D(64) → MaxPooling → Flatten → Dense(64) → Dense(10, softmax).
3. **Evaluación:** curvas de accuracy y loss, matriz de confusión y reporte de clasificación por dígito.
4. **Optimización:** Dropout (25% en capas convolucionales y 50% en la capa densa), Early Stopping (paciencia de 15 épocas, restaurando los mejores pesos), hasta 100 épocas y optimizador Adam con learning rate de 0.001.

## Herramientas

Python · TensorFlow/Keras · scikit-learn · pandas · NumPy · matplotlib · seaborn

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook
```

## Autora

**Valentina Paz Cerda Gana**: enfermera con especialidad en Ciencia de Datos (Talento Digital para Chile, 2026).
[LinkedIn](https://www.linkedin.com/in/valentina-paz-cerda-gana-73a887364/) · [GitHub](https://github.com/vcerdagana)
