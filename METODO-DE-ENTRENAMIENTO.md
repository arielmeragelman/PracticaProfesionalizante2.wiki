El siguiente paso es el utilizado para compilar el modelo que luego sera entrenado.

model.compile(optimizer='adam',
                  loss='categorical_crossentropy',
                  metrics=['accuracy'])

El método es el último paso para definir un modelo y especifica como se va a entrenar.

Para nuestro caso establecimos la funcion de pérdida (para analizar el error acumulado) usando categorical_crossentropy
Recomendamos leer sobre los metodos de analisis de perdida de la siguiente nota:
https://logongas.es/doku.php?id=clase:iabd:pia:2eval:tema07
El modelo actualmente entrenado con categorial_cossentropy podria cambiarse y usar **binary_crossentropy** considerando que estamos trabajando bajo un esquema de clasificacion entre dos opciones podriamos optar por el modelo binario 


El optimizador que es utilizado para recalcular los pesos de la matriz neuronal es el "adam" 
Recordamos que el optimizador es el encargado de definir la funcion para modificar los valores de la matriz de peso en funcion de los valores obtenidos durante el ciclo actual de entrenamiento, en el caso de los modelos full connected de deep learning se trabaja con el concepto de backpropagation.
https://datasmarts.net/es/que-es-un-optimizador-y-para-que-se-usa-en-deep-learning/
![cn4](https://github.com/arielmeragelman/PracticaProfesionalizante2/assets/24549558/a52649c3-a137-41fc-b330-17ba6df95d4d)
El algoritmo Adam combina las bondades de AdaGrad y RMSProp. Se mantiene un factor de entrenamiento por parámetro y además de calcular RMSProp, cada factor de entrenamiento también se ve afectado por la media del momentum del gradiente.
Sugerimos fuertemente el siguiente documento para comprender el rendimiento de adam con respecto a otros modelos y poder considerar si modificar el mismo
https://velascoluis.medium.com/optimizadores-en-redes-neuronales-profundas-un-enfoque-pr%C3%A1ctico-819b39a3eb5

Por último las métricas para analizar el modelo se establecieron con metrics en "accuracy"
Esto sirve para analizar la eficiencia del modelo al predecir valores posterior al entrenamiento, es decir con el modelo ya entrenado.
Entre las opciones que podriamos haber usado y se podrian modificar esta:
Clasificación con 2 posibles valores
Binary Crossentropy
Accuracy
Precision
Recall o Sensitivity
F1-score
Area under the curve (AUC)
Clasificación con más de 2 posibles valores
Categorical Crossentropy
Categorical Accuracy


![image](https://github.com/arielmeragelman/PracticaProfesionalizante2/assets/24549558/a7e2f4d0-2c2a-49cb-9d61-476caded2c4a)

