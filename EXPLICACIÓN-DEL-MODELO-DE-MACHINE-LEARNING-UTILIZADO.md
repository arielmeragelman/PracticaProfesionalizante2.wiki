El modelado se realizo usando la libreria Keras y vamos a citar los principales metodos que encontramos en nuestro codigo y sus parametros

## tf.keras.saving.save_model
https://www.tensorflow.org/api_docs/python/tf/keras/saving/save_model

(
    model, filepath, overwrite=True, save_format=None, **kwargs
)

Args
model	Keras model instance to be saved.
filepath	str or pathlib.Path object. Path where to save the model.
overwrite	Whether we should overwrite any existing model at the target location, or instead ask the user via an interactive prompt.
save_format	Either "keras", "tf", "h5", indicating whether to save the model in the native Keras format (.keras), in the TensorFlow SavedModel format (referred to as "SavedModel" below), or in the legacy HDF5 format (.h5). Defaults to "tf" in TF 2.X, and "h5" in TF 1.X.

------------------

## tf.keras.preprocessing.image.ImageDataGenerator
*Generate batches of tensor image data with real-time data augmentation.

Args
featurewise_center	Boolean. Set input mean to 0 over the dataset, feature-wise.
samplewise_center	Boolean. Set each sample mean to 0.
featurewise_std_normalization	Boolean. Divide inputs by std of the dataset, feature-wise.
samplewise_std_normalization	Boolean. Divide each input by its std.
zca_epsilon	epsilon for ZCA whitening. Default is 1e-6.
zca_whitening	Boolean. Apply ZCA whitening.
rotation_range	Int. Degree range for random rotations.
width_shift_range	Float, 1-D array-like or int
float: fraction of total width, if < 1, or pixels if >= 1.
1-D array-like: random elements from the array.
int: integer number of pixels from interval (-width_shift_range, +width_shift_range) - With width_shift_range=2 possible values are integers [-1, 0, +1], same as with width_shift_range=[-1, 0, +1], while with width_shift_range=1.0 possible values are floats in the interval [-1.0, +1.0).
height_shift_range	Float, 1-D array-like or int
float: fraction of total height, if < 1, or pixels if >= 1.
1-D array-like: random elements from the array.
int: integer number of pixels from interval (-height_shift_range, +height_shift_range) - With height_shift_range=2 possible values are integers [-1, 0, +1], same as with height_shift_range=[-1, 0, +1], while with height_shift_range=1.0 possible values are floats in the interval [-1.0, +1.0).
brightness_range	Tuple or list of two floats. Range for picking a brightness shift value from.
shear_range	Float. Shear Intensity (Shear angle in counter-clockwise direction in degrees)
zoom_range	Float or [lower, upper]. Range for random zoom. If a float, [lower, upper] = [1-zoom_range, 1+zoom_range].
channel_shift_range	Float. Range for random channel shifts.
fill_mode	One of {"constant", "nearest", "reflect" or "wrap"}. Default is 'nearest'. Points outside the boundaries of the input are filled according to the given mode:
'constant': kkkkkkkk|abcd|kkkkkkkk (cval=k)
'nearest': aaaaaaaa|abcd|dddddddd
'reflect': abcddcba|abcd|dcbaabcd
'wrap': abcdabcd|abcd|abcdabcd
cval	Float or Int. Value used for points outside the boundaries when fill_mode = "constant".
horizontal_flip	Boolean. Randomly flip inputs horizontally.
vertical_flip	Boolean. Randomly flip inputs vertically.
rescale	rescaling factor. Defaults to None. If None or 0, no rescaling is applied, otherwise we multiply the data by the value provided (after applying all other transformations).
preprocessing_function	function that will be applied on each input. The function will run after the image is resized and augmented. The function should take one argument: one image (Numpy tensor with rank 3), and should output a Numpy tensor with the same shape.
data_format	Image data format, either "channels_first" or "channels_last". "channels_last" mode means that the images should have shape (samples, height, width, channels), "channels_first" mode means that the images should have shape (samples, channels, height,width). It defaults to the image_data_format value found in your Keras config file at ~/.keras/keras.json. If you never set it, then it will be "channels_last".
validation_split	Float. Fraction of images reserved for validation (strictly between 0 and 1).
dtype	Dtype to use for the generated arrays.
Raises
ValueError	If the value of the argument, data_format is other than "channels_last" or "channels_first".
ValueError	If the value of the argument, validation_split > 1 or validation_split < 0.


### En nuestro codigo utilizamos los parametros:
**rescale= 1./255** > esto es asi para poder normalizar los valores de RGB, esto es debido a que si no normalizamos las imagenes con valores de pixel mas altos (en una imagen colores mas proximos al totalmente blanco) van a generar un sesgo a favor de las mismas contra imagenes con tonos mas oscuros, a su vez keras trabaja mejor con valores normalizados entre 0 y 1 .

**validation_split=0.2**  > genera una reserva de las imagenes para la parte de validacion.



## datagen.flow_from_directory()

Toma el objeto datagen que generamos con ImageDataGenerator y se le indica principalmente el directorio sobre el cual debera realizar el proceso de aumentation
### Los parametros son:
	**Path** de donde debera buscar los archivos para el dataset aumentation
	**target_size** > es una tupla de valores a los cuales se redimencionaran todas las imagenes que se encuentren en la carpeta previamente indicada
	**batch_size** > el tamaño de cada batch de imagenes que seran procesadas 
	**subset** > si se establecio el parametro validation_split en el objeto, se debera determinar que grupo de imagenes conforman cada parte  ("training" o "validation") 


## keras.applications.MobileNetV2
https://www.tensorflow.org/api_docs/python/tf/keras/applications/mobilenet_v2/MobileNetV2

### Esta funcion devuelve un modelo de clasificacion de imagenes pre entrenado en keras que permite incluir los pesos pre entrenados con ImageNet

Args
input_shape	Optional shape tuple, to be specified if you would like to use a model with an input image resolution that is not (224, 224, 3). It should have exactly 3 inputs channels (224, 224, 3). You can also omit this option if you would like to infer input_shape from an input_tensor. If you choose to include both input_tensor and input_shape then input_shape will be used if they match, if the shapes do not match then we will throw an error. E.g. (160, 160, 3) would be one valid value.
alpha	Float, larger than zero, controls the width of the network. This is known as the width multiplier in the MobileNetV2 paper, but the name is kept for consistency with applications.MobileNetV1 model in Keras.
If alpha < 1.0, proportionally decreases the number of filters in each layer.
If alpha > 1.0, proportionally increases the number of filters in each layer.
If alpha = 1.0, default number of filters from the paper are used at each layer.
include_top	Boolean, whether to include the fully-connected layer at the top of the network. Defaults to True.
weights	String, one of None (random initialization), 'imagenet' (pre-training on ImageNet), or the path to the weights file to be loaded.
input_tensor	Optional Keras tensor (i.e. output of layers.Input()) to use as image input for the model.
pooling	String, optional pooling mode for feature extraction when include_top is False.
None means that the output of the model will be the 4D tensor output of the last convolutional block.
avg means that global average pooling will be applied to the output of the last convolutional block, and thus the output of the model will be a 2D tensor.
max means that global max pooling will be applied.
classes	Optional integer number of classes to classify images into, only to be specified if include_top is True, and if no weights argument is specified.
classifier_activation	A str or callable. The activation function to use on the "top" layer. Ignored unless include_top=True. Set classifier_activation=None to return the logits of the "top" layer. When loading pretrained weights, classifier_activation can only be None or "softmax".
**kwargs	For backwards compatibility only.


### Parametros utilizados:
**input_shape** > Toma una tupla de datos con la resolucion de las imagenes que seran utilizadas, el valor por defecto es si la imagen es (224,224,3)
Como previamente definimos un parametro IMAGE_SIZE para redimencionar las imagenes , usamos este mismo parametro para definir las dimenciones que se usaran (IMAGE_SIZE,IMAGE_SIZE,3)
**include_top** > Se utiliza para para incluir una capa totalmente conectada al final del modelo ,en nuestro caso es fundamental poner como False esta caracteristica ya que en el caso de poner una capa interconectada al final nos llevaria a que debamos dejar predefinido las dimenciones de las imagenes a analizar, por otro lado el modelo realizaria la etapa de interpretación de resultados bajo un criterio que controlaria el modelo y no bajo el que nosotros sumemos en una proxima capa.
https://stackoverflow.com/questions/46036522/defining-model-in-keras-include-top-true
**weights** > Nombre de los pesos pre definidos para entrenar el modelo, en caso de que no se defina ninguno generara valores aleatoreos.


## keras.Sequential
Es un metodo de keras utilizado para definir un contenedor que contenga a nuestro modelo.
Los parametros que pasamos en nuestro caso es:

### [base_model,Conv2D,Dropout,GlobalAveragePooling2D,Dense]
Estos valores corresponden a una lista de capas que vamos a agregar al modelo secuencial, donde la primer capa es el modelo pre entrenado que utilizamos por medio de la transferencia de conocimientos.
El 2do es una capa

### Conv2D(filters,kernel_size,activation)
Tal que se apliquen filtros a la imagen para poder obtener features para analizar.
parametros:
**filters** > Es el numero de filtros o de analisis que se deberan realizar sobre la imagen y de los cuales se aprendera.
**kernel_size** > Es el tamaño de la matriz de convolucion que se utilizara para el proceso de aprendizaje
**activation** > define que funcion de activacion se utilizara LUEGO de ejecutar la convolucion

## Dropout(0.2)
https://towardsdatascience.com/understanding-and-implementing-dropout-in-tensorflow-and-keras-a8a3a02c1bfa

Permite generar un ruido aleatoreo en cada etapa de entrenamiento del modelo para evitar el overfitting , omitiendo de forma aleatorea un porcentaje de neuronas 

## GlobalAveragePooling2D()
Tiene la utilidad de reducir la posibilidad de un overfitting (como un efecto secundario) al producir una pérdida de datos al realizar una reducción dimensional, en el caso del AveragePooling lo que realiza es calcular la media de cada una de las (filas-columnas) de la 3er dimensión, y genera un proceso similar al flatten (de distribuir todos los atributos en un esquema unidimencional) pero reduciendo la cantidad de atributos al obtener la media de ellos.

![cn1](https://github.com/arielmeragelman/PracticaProfesionalizante2/assets/24549558/8436841f-37a0-4bf8-a440-d6faeac340b7)
https://keepcoding.io/blog/capas-pooling-red-neuronal-convolucional/

## keras.layers.Dense()
Agrega una capa oculta fully-connected al modelo

https://machinelearningknowledge.ai/keras-dense-layer-explained-for-beginners/
![cn2](https://github.com/arielmeragelman/PracticaProfesionalizante2/assets/24549558/c1cff91c-ad96-4203-9fc0-2878288591cc)

### Parametros utilizados
**units** > Hace referencia al tamaño de salida de la capa
**activation** > hace referencia a la funcion de activación utilizada
El calculo que se realiza sobre esta capa es:
 output = activation(dot(input, kernel) + bias)
El producto matricial entre la matriz de entrada por el kernel (matriz de peso generada por el modelo), sumado el valor del bias, y a esto se aplica la función de activación
La función utilizada es softmax la cual tiene la intención de servir como ultima capa para el clasificador.Esto es debido a que es una funcion de probabilidad que trabajara convirtiendo el rango de valores en una probabilidad entre 0 y 1
Dado a que nuestro modelo busca clasificar en 2 categorías las imágenes, es que definimos 2 neuronas de salidas las cuales se repartiran un valor de probabilidad de activación entre 0 y 1 entre ellas

![cn3](https://github.com/arielmeragelman/PracticaProfesionalizante2/assets/24549558/ad21c9ba-df70-488b-b1ab-ca8025f0273d)

