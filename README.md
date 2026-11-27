# Clasificacion de globulos blancos con una red convolucional

Karol Alexis Alvarado Davila - A01751711

Inteligencia artificial avanzada para la ciencia de datos (TC3009C.601)

Momento de Retroalimentacion: Modulo 5 Implementacion de un modelo de deep learning. (Portafolio Implementacion)

## Problema

Se clasifica la imagen de un globulo blanco en uno de cuatro tipos: eosinofilo, linfocito, monocito o neutrofilo. Este conteo forma parte de la biometria hematica y normalmente se hace a mano en el microscopio. El modelo es una red neuronal convolucional hecha con Keras y TensorFlow.

## Contenido del repositorio

- notebooks/reporte.ipynb: primera version del reporte, con un modelo base y un modelo ajustado (aumento de datos y dropout juntos). Todas las celdas estan ejecutadas.
- notebooks/reporte_v2.ipynb: segunda version del reporte, que aplica tres de las areas de mejora de la primera: validacion separada por celula, aumento de datos y dropout evaluados por separado, y mas epocas con early stopping. Agrega precision, recall y F1-score por clase. Todas las celdas estan ejecutadas.
- modelos/modelo_base.keras y modelos/modelo_ajustado.keras: modelos de la primera version.
- modelos/v2/modelo_base.keras, modelo_aumento.keras, modelo_dropout.keras y modelo_aumento_dropout.keras: los cuatro modelos de la segunda version. El modelo final es modelo_aumento.keras.
- data/dataset2-master: imagenes del dataset, separadas en TRAIN, TEST y TEST_SIMPLE.

## Datos

Se usa el dataset Blood Cell Images de Paul Mooney, disponible en Kaggle:

https://www.kaggle.com/datasets/paultimothymooney/blood-cells

El dataset esta incluido en el repositorio, en la carpeta data/dataset2-master, asi que no hace falta descargarlo para correr los notebooks. La estructura es la siguiente:

    data/
      dataset2-master/
        images/
          TRAIN/
          TEST/
          TEST_SIMPLE/
        labels.csv
    modelos/
      v2/
    notebooks/
      reporte.ipynb
      reporte_v2.ipynb

Las imagenes de TRAIN y TEST son versiones aumentadas (rotadas, desplazadas o volteadas) de pocas celulas originales. El numero al inicio de cada archivo indica de que celula sale la imagen, por ejemplo _12_8079.jpeg sale de la celula 12 de su clase. TRAIN tiene 277 celulas y TEST tiene 71. La segunda version usa ese numero para separar la validacion por celula: 222 celulas para entrenar y 55 para validar, sin celulas compartidas.

## Resultados

Primera version (notebooks/reporte.ipynb), accuracy en por ciento. La validacion se saco al azar por imagen y compartia celulas con el entrenamiento.

| Conjunto | Modelo base | Modelo ajustado |
|---|---|---|
| Entrenamiento | 94.84 | 95.51 |
| Validacion | 86.99 | 95.23 |
| Prueba | 72.82 | 87.01 |

Segunda version (notebooks/reporte_v2.ipynb). Validacion separada por celula; el modelo final se eligio con el F1 promedio de validacion, sin usar la prueba.

| Modelo | Accuracy validacion | F1 validacion | Accuracy prueba | F1 prueba |
|---|---|---|---|---|
| Base | 94.66 | 0.9482 | 81.70 | 0.8229 |
| Solo aumento (final) | 96.79 | 0.9690 | 82.39 | 0.8275 |
| Solo dropout | 95.90 | 0.9605 | 84.56 | 0.8503 |
| Aumento y dropout | 96.63 | 0.9675 | 82.27 | 0.8272 |

Metricas del modelo final en prueba:

| Clase | Precision | Recall | F1 | Falsos negativos | Falsos positivos |
|---|---|---|---|---|---|
| Eosinofilo | 0.7017 | 0.8154 | 0.7543 | 115 | 216 |
| Linfocito | 0.9965 | 0.9097 | 0.9511 | 56 | 2 |
| Monocito | 0.9160 | 0.7565 | 0.8286 | 151 | 43 |
| Neutrofilo | 0.7416 | 0.8141 | 0.7762 | 116 | 177 |

El conjunto de prueba tiene 2487 imagenes de 71 celulas que no se usaron en el entrenamiento.

Puntos principales de la segunda version:

- La validacion por celula no cerro la diferencia con la prueba (96.79 contra 82.39 por ciento en el modelo final), asi que esa diferencia no se debia solo a las celulas compartidas.
- El aumento de datos y el dropout mejoran al modelo base por separado, pero corrigen errores distintos: el aumento de datos mejora el eosinofilo y el dropout el monocito y el neutrofilo.
- El modelo final tiene menos accuracy en prueba que el de la primera version (82.39 contra 87.01 por ciento). Entrena con 222 celulas en lugar de 277 y se elige sin ver la prueba.
- En el modelo final el riesgo clinico principal es contar eosinofilos de mas (216 falsos positivos) y monocitos de menos (151 falsos negativos).

El analisis completo esta en los reportes.

## Uso del modelo

La seccion Aplicacion de cada reporte define la funcion clasificar, que recibe la ruta de una imagen y regresa la clase predicha con su probabilidad. En la segunda version usa el modelo guardado en modelos/v2/modelo_aumento.keras.

Los modelos de la segunda version se entrenaron con TensorFlow 2.21 (Keras 3). Para cargarlos hace falta una version de Keras 3.
