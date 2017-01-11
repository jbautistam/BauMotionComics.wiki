# Introducción a BauMotionComics

**BauMotionComics** es una aplicación para la creación de presentaciones y cómics con movimiento.

La aplicación utiliza las posibilidades del entorno de WPF para el manejo de textos, gráficos, imágenes y animaciones para crear presentaciones dinámicas.

![BauMotionComics](http://ant2e6.webs-interesantes.es/Aplicaciones/BauMotionComics.jpg)

Las presentaciones de **BauMotionComics** utilizan dos tipos de archivos:

* **Archivos gráficos:** imágenes que se van a presentar.
* **Archivos con extensión cml:** donde se definen en lenguaje XML los gráficos e imágenes que se van a utilizar y las animaciones y efectos.

Todos estos archivos se deben colocar bajo un directorio, todo el contenido de este directorio y sus subdirectorios son los que componen nuestra presentación. **BauMotionComics** no impone una estructura de directorios / subdirectorios especial.

> **Nota:** posiblemente en las siguientes versiones se ofrezca la posibilidad de comprimir todos los recursos y archivos XML en un único fichero.

## Formulario de la aplicación
El formulario principal de la aplicación muestra en la lista izquierda todos los archivos de presentación localizados. Para cambiar el directorio base desde el que se buscan las presentaciones, simplemente tenemos que pulsar el primer icono de la barra de herramientas y seleccionar un directorio.

Una vez seleccionado un directorio con presentaciones, se mostrará en la lista de la izquierda una serie de imágenes con las diferentes presentaciones:

![Lista de presentaciones](http://ant2e6.webs-interesantes.es/Aplicaciones/BauMotionComics/Introduccion/Lista-de-presentaciones.jpg)

## Lista de presentaciones

Pulsando dos veces sobre cualquiera de ellas, se abrirá la presentación en la sección principal de la aplicación:

![Presentación](http://ant2e6.webs-interesantes.es/Aplicaciones/BauMotionComics/Introduccion/Abrir-presentacion.jpg)
## Mostrar una presentación


Una vez abierta una presentación, con la barra de herramientas de la parte superior derecha podemos pasar a la siguiente animación o página así como a la página anterior. El botón Ejecutar automáticamente ejecuta las acciones una por una hasta el final.

## Edición de presentaciones
Podemos crear nuestras presentaciones o cómics en movimiento pulsando los botones Crear cómic y Editar cómic de la barra de herramientas de la parte superior izquierda de la aplicación.

Si pulsamos el botón Editar cómic se nos abrirá la ventana de edición de presentaciones:

![Edición de presentaciones](http://ant2e6.webs-interesantes.es/Aplicaciones/BauMotionComics/Introduccion/Editar-presentacion.jpg)

### Editar presentación

En esta ventana, en la parte izquierda aparecen los diferentes archivos que componen nuestra presentación. En este caso, bajo el directorio Images se encuentran los archivos de imagen. Los archivos con extensión cml y xml contienen las instrucciones para la presentación de las animaciones.

Para editar uno de estos archivos simplemente debemos pulsar dos veces sobre ellos:

![Edición de un archivo de presentación](http://ant2e6.webs-interesantes.es/Aplicaciones/BauMotionComics/Introduccion/Archivo-de-presentacion.jpg)

## Archivo de presentación

Desde el editor podemos realizar las modificaciones que deseemos en nuestra presentación.

Para conocer la estructura y el sistema utilizado en los archivos de presentación lea el artículo sintaxis de archivos de presentación .
