DESCRIPCION DEL PROYECTO
El proyecto nace como una solución a la problemática planteada por la empresa “A” la cual, luego de una entrevista previa, dejo en claro un inconveniente que tiene al recibir numerosas imágenes (registro fotográfico) para utilizar como respaldo documental de las tareas realizadas, muchas de estas imágenes no cumplían con los requisitos que establecía la política de calidad de la empresa en la cual la imagen debía está bien enfocada y poder servir para determinar las características técnicas del objeto registrado. 
Para buscar una solución a este inconveniente se planteó la opción de crear un filtro automatizado que informe cuando una imagen no cumpla con los requisitos impuestos. Para la realización de este filtro se propuso el desarrollo de un software que mediante inteligencia artificial simulara el mismo criterio de evaluación que realizaban los empleados de la empresa “A”, así es que se procede a una tarea de investigación previa donde se busca bibliografía de proyectos previamente desarrollados para este fin.
Luego de elegir un proyecto de código abierto que mostraba resultados prometedores en su fase de desarrollo, pasamos a replicar dicho sistema para nuestros casos de prueba, luego de realizar numerosas pruebas encontramos algunas ventajas y desventajas sobre el mismo de las cuales vamos a resaltar.
PRO: 
Un software que utiliza librerías actualizadas y de gran renombre (Keras)
El esquema del desarrollo permite de forma sencilla escalar el proyecto para mejorar el rendimiento o cambiar las características del mismo ante un cambio de los requerimientos
Relativo poco tiempo de computo necesario para el entrenamiento de los modelos
Sencillez de código
CONTRA:
El proyecto no mostraba buenos resultados iniciales para todas las imágenes seleccionadas
El dataset utilizado para el entrenamiento estaba limitado a imágenes que fueron obtenidas con una cantidad de luz muy buena, y con alto contraste en toda su extensión

Luego de evaluar las posibilidades se decidió avanzar con el proyecto obteniendo mejores resultados luego de varias pruebas con distintos hiperparametros durante el desarrollo del modelo (evaluaciones realizadas en el notebook “clasificar_imagenes_notebook.ipynb”)
El problema generado por el sesgo en el dataset se decidió en una primera instancia resolverlo generando funciones específicas de medición de la luminosidad y el contraste de las imágenes, permitiendo filtrar las mismas al no cumplir con los requisitos necesarios para la correcta predicción de estas, y poder resguardar las imágenes en un futuro para la creación de un nuevo dataset más amplio que pueda tener mayor generalización en su análisis para situaciones de bajo contraste o luminosidad excesivamente alta o baja.


NOTA:
Al momento de redactar el presente documento las funciones para el filtrado de las imágenes (sub o sobre expuestas, así como también las que tengan bajo contraste) fue desarrollado e implementado en el código de producción, queda pendiente de resolver los valores optimos de threshold para el filtrado de estos valores, por lo que esta funcionalidad estará disponible en la próxima versión disponible, actualmente el front end devuelve los valores obtenidos con estos filtros pero no se ejecutan en el orden optimo  (Evaluación de luminosidad > Evaluación de contraste > Predicción de calidad de imagen).
Es así que el modelo tiene como debilidad un bajo nivel de accuracy ante imágenes con bajo contraste o con una sub o sobre exposición de luz.


El proyecto quedo definido en una web app que puede ser ejecutada desde la mayoría de los navegadores actuales en el mercado (IE,Chrome,Mozilla Firefox,Opera).
Se entrega el código listo para ser instalado localmente o en cualquier servidor remoto que tenga previamente instalado python > 3.8 y posibilidad de abrir los puertos que vayan a ser configurados en flask para funcionar, por defecto port:5000.
Se deberá establecer un acceso FTP o SFTP o similar para poder cargar en la carpeta /Dataset los archivos que se vayan a utilizar para entrenar el modelo.
Por último se recomienda seguir los pasos indicados en el archivo README.md que contienen la explicación del proceso de instalación, ejecución, y uso del sistema.


![image](https://github.com/arielmeragelman/PracticaProfesionalizante2/assets/24549558/883088c1-ef6d-4270-be31-ce89d98c5c5e)


PracticaProfesionalizante2\front   : Contiene los archivos necesarios para el funcionamiento del Front del proyecto, el mismo está montado sobre un servidor Flask en python.

PracticaProfesionalizante2\front\templates : Contiene los archivos HTML que se utilizaran para renderizar la estructura de cada una de las páginas que utilizaremos para el proyecto

PracticaProfesionalizante2\front\app.py :  Archivo python utilizado para ejecutar la secuencia de comandos de flask y poner a funcionar correctamente el servidor con la configuración necesaria.


PracticaProfesionalizante2\analisis_imagenes_borrosas : Contiene los archivos para hacer funcionar el sistema de aprendizaje y predicción 


PracticaProfesionalizante2\analisis_imagenes_borrosas\Dataset: Contiene tres carpetas que separan las imágenes en categorías (según el tipo de imagen que se obtuvo)

PracticaProfesionalizante2\analisis_imagenes_borrosas\ defocused_blurred: Contiene imágenes que están fuera de foco o borrosas

PracticaProfesionalizante2\analisis_imagenes_borrosas\ motion_blurred: Contiene imágenes movidas

PracticaProfesionalizante2\analisis_imagenes_borrosas\sharp: Contiene imágenes de buena calidad

PracticaProfesionalizante2\analisis_imagenes_borrosas\Entrenamiento\test : Contiene las carpetas que se utilizaran para el test del modelo

PracticaProfesionalizante2\analisis_imagenes_borrosas\Entrenamiento\train : Contiene las carpetas que se utilizaran para el entrenamiento del modelo



PracticaProfesionalizante2\analisis_imagenes_borrosas\Entrenamiento\test\blurImage : Contiene las imágenes borrosas que se utilizaran para el test del 
modelo

PracticaProfesionalizante2\analisis_imagenes_borrosas\Entrenamiento\test\sharp : Contiene las imágenes correctas que se utilizaran para el test del 
modelo

PracticaProfesionalizante2\analisis_imagenes_borrosas\Entrenamiento\train\blurImage : Contiene las imágenes borrosas que se utilizaran para el 
entrenamiento del modelo

PracticaProfesionalizante2\analisis_imagenes_borrosas\Entrenamiento\train\sharp : Contiene las imágenes correctas que se utilizaran para el entrenamiento 
del modelo

PracticaProfesionalizante2\analisis_imagenes_borrosas\Log: Contiene los archivos de log que se usaran para guardar registro de los eventos del sistema

PracticaProfesionalizante2\analisis_imagenes_borrosas\Log\ proceso_entrenar.log : Guarda los registros de todos los procesos y ejecución de la app

PracticaProfesionalizante2\analisis_imagenes_borrosas\Log\ resultados.log : Guarda los registros de los resultados obtenidos durante los procesos de 
entrenamiento

PracticaProfesionalizante2\analisis_imagenes_borrosas\Modelos: Contiene los modelos entrenados y los archivos con los datos de entrenamiento

PracticaProfesionalizante2\analisis_imagenes_borrosas\Modelos\Main: Contiene el último modelo vigente

PracticaProfesionalizante2\analisis_imagenes_borrosas\modelo_yyyy_mm_dd_sectimestamp: Contiene un backup de un modelo entrenado en la fecha dd/mm/yyyy : 
sectimestamp

PracticaProfesionalizante2\analisis_imagenes_borrosas\modelo_yyyy_mm_dd_sectimestamp.pkl : archivo con los parámetros con los que se configuro el modelo 
dado, y las métricas obtenidas durante su evaluación

PracticaProfesionalizante2\analisis_imagenes_borrosas\Predictor\files: Carpeta donde se guardaran temporalmente los archivos que se suban desde el front 
para ser analizados por el modelo seleccionado.



PracticaProfesionalizante2\analisis_imagenes_borrosas\SRC: Carpeta que contiene las librerías y modulos locales creados específicamente para este 
proyecto

PracticaProfesionalizante2\analisis_imagenes_borrosas\SRC\config.py: Archivo de configuración del log del proyecto

PracticaProfesionalizante2\analisis_imagenes_borrosas\SRC\manejo_imagen.py: Archivo de librería con funciones para detección de imágenes sobre expuestas, 
sub expuestas, o con bajo contraste

PracticaProfesionalizante2\analisis_imagenes_borrosas\SRC\predecir.py: Archivo de librería con las funciones necesarias para predecir la calidad de una 
imagen determinada con un modelo determinado.

PracticaProfesionalizante2\analisis_imagenes_borrosas\SRC\training.py: Archivo de librería con las funciones necesarias para modelar, entrenar, 
resguardar, y escribir los modelos

PracticaProfesionalizante2\analisis_imagenes_borrosas\Test: Carpeta que contiene los test a realizar para validad el correcto funcionamiento del sistema

PracticaProfesionalizante2\analisis_imagenes_borrosas\Test\t_entreno.py: Archivo de test unitarios para los modulos de logging, modelado, respaldo del 
modelo.



PracticaProfesionalizante2\analisis_imagenes_borrosas\Test\t_integracion.py: Archivo de test de integración para evaluar la ejecución completa del 
proceso de entrenamiento.

Contiene también un test (test_post) que realiza un test de post train en el cual se verifica que el modelo tenga un valor de accuracy superior a un 
umbral indicado



PracticaProfesionalizante2\analisis_imagenes_borrosas\Test\t_predecir.py: Archivo de test unitario para evaluar el módulo de predicción



PracticaProfesionalizante2\analisis_imagenes_borrosas\Test\t_pretrain.py: Archivo de test de pre train para evaluar que el set de datos a utilizar sea 
válido (sean imágenes las cuales puedan ser abiertas como tales.)



PracticaProfesionalizante2\analisis_imagenes_borrosas\entrenar.py: Archivo python con la secuencia de comandos necesarias para realizar un entrenamiento 
de un modelo a partir de los parámetros obtenidos



PracticaProfesionalizante2\analisis_imagenes_borrosas\predecir.py: Archivo de python con la secuencia de comandos necesarios para realizar una predicción 
de una imagen determinada con un modelo determinado



PracticaProfesionalizante2\requirements.txt: Archivo de texto con las librerías necesarias para ejecutar el proyecto.





