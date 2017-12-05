# Proyecto de Visualización de Datos con Python
# Marco Teórico 
## PYTHON 
Python es un lenguaje de programación interpretado (capaz de analizar y ejecutar otros programas) cuya orientación se basa en una sintaxis de codigo legible. Siendo python un lenguaje multiparadigma se convierte en un herramienta de programación muy diversa, dinamico y adaptable.

Es administrado por la Python Software Foundation. posee una licencia de código abierto, denominada Python Software Foundation License, que es compatible con la Licencia públic general de GNU.

Conociendo las capacidades de python encontramos en este lenguaje la oportunidad de programar un sin fin de códigos y en este caso tenemos la lecturda de información a partir de panda en jupyter y presentación con lo que es bokeh.


## Libreria
### Pandas
Pandas es un paquete de Python que proporciona estructuras de datos similares a los dataframes de R. Pandas depende de Numpy, la libreria que añade un potente tipo matricial a Python. Los principales tipos de datos que puede representarse con pandas son:
* Datos tabulares con culmnas de tipo heterogéneo con etiquetas en columnas y filas.
* Series temporales.

Pandas proporciona herramientas que permiten:
* Leer y escribir datos en diferentes formatos: CSV, Microsoft Excel, bases SQL y formatos HDF5.
* Seleccionar y filtrar de manera sencilla tablas de datos en funcion de posición, valor o etiquetas.
* Fusionar y unir datos.
* Transformar datos aplicando funciones tanto en globas como por venta.
* Manipulación de series temporales
* Hacer gráficas

### Bokeh
Bokeh es un libreria interactiva de visualización de datos que se orienta a los navegadores web para presentaciones de datos. Bokeh como logro primordial es que otorga la capacidad de construir gráficas elegantes, consistentes e interactivas.

## Jupyter
Jupyter es una herramienta fantástica que se está conviertiendo en el standar en el mundo del análisis de datos.Jupyter nos ofrece una shell interactiva vía web, a la que podemos acceder desde un navegador. La shell está organizada  en pequeños bloques, cada bloque puedes contener texto arbitrario formateado en Markdown, fórmulas metemáticas en LaTex, código en multitud de lenguajes, resultados, graficos, vídeos, widgets o cualquier elemento multimedia.

# Propuesta de Visualización

## Instalación de librerias

Para la instalación de panda, bokeh y jupyter tendremos que ir a la direccion en la que se ha instalado Python:

> cd C:\Users\local_user\AppData\Local\Programs\Python\Python36-32

Luego nos dirigimos hacia la carpeta Scripts que se encuentra dentro del directorio de Python:

> cd Scripts

Una vez dentro podemos instalar los Scripts necesarios para el uso del presente trabajo. Cada línea de comando debe ser ejecutada una vez terminada cada instalación de las librerias:

> pip3 install jupyterhub


> pip3 install pandas


> pip3 install bokeh

## Generación de información

### Carga de información:

![Importación_Infromación](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24581357_1531649613596455_1908777287_n.png?oh=be6ccb94da71c7e61a2073ddd0fa3cb2&oe=5A289A41)

>57738 rows × 42 columns

Con la libreria de panda cargamos el archivo en este caso un .csv para su importacion y posterior ejecución, elaboración y desarrollo del presente proyecto. 

### Visualización de información:

![Visualiacion de un dataframe](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24898786_1531662730261810_784933277_n.png?oh=c3fe5b5836a0cba7f878c9d9af14f1a8&oe=5A2884A0)

>57738 rows × 10 columns

Cuando se trabajo con bases de datos el problema principal es el abarcar la totalidad de datos siendo estos un cantidad enorme y el requerimiento a procesar es especifico, surge la necesidad de depurar información para eso contamos con los dataframes.

### Generar graficos:

Para visualizar la información podemos recurir a la utilización de graficas como herramienta de analicis de información, trabajando a partir de la filtración de los datos.

![Grafica1](https://scontent.fgye1-1.fna.fbcdn.net/v/t35.0-12/24197430_1559491067479834_1366831100_o.png?oh=bfe88fbb9f71333e5136cf85445a96e5&oe=5A289719)

Este ejemplo de grádica es una generada a partir de una plantilla de la pagina de [Bokeh](https://bokeh.pydata.org/en/latest/docs/gallery.html) que proporsiona vario modelos.

### Filtración de datos

![Filtrar Datos](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-12/24891891_1531685360259547_1370153964_n.png?oh=a9363b893a715ed62c45c43d2243bcaf&oe=5A28DCCE)

> 149 rows × 42 columns

La filtración de datos es una acción no extrictamente para trabajar con una base de datos, pero aporta con la rapida identificación de datos además de hacer la busqueda de estos más rapida e inclusive más presisa.

#### Bibliografía
* https://www.paradigmadigital.com/dev/jupyter-data-science-aplicada/
* https://bokeh.pydata.org/en/latest/
* https://www.datacamp.com/courses/interactive-data-visualization-with-bokeh
* https://bioinf.comav.upv.es/courses/linux/python/pandas.html
* http://pythonhow.com/data-analysis-with-python-pandas/
