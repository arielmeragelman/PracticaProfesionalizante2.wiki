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
