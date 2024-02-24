<h1>Introduccion</h1> <br>
El objetivo del control de errores, es crear una centralizacion de la dinamica general del sitio. Mediante el firmado de cada lugar en la navegacion, se certifica el contenido y el motor solo sirve aquello que tiene instanciado. De establecerse una excepcion, pueda ser por dos conceptos nuevos que he dimensionado, uno hace referencia al procesado del script, alertando de la posibilidad de un XSS y el otro hace referencia al estado del trafico, alertando de un posible MIM (Man In The Middle). Hay que decir que no es un proceso especializado en la deteccion de este tipo de actividad maliciosa, sino que contempla como una de las muchas posibilidades de un error tipo 600 o 700, que son las dos nuevas categorias que he dimensionado.

Estoy aislando el codigo para subirlo en formato API y que quede disponible para quien quiera usarlo o contribuir con sus aportes en la mejora del codigo.

Se han contemplado todos los estados posibles del servidor, desde el estado 100 hasta el 500, dentro de los estados normalizados del dinamismo, y los estados 600 y 700 como lo ya anteriormente aclarado.

La tecnica que uso, es un arbol de navegacion en php, el cual no hace referencia exacta a la navegacion en HTML, sino que es la forma como el controlador se gestiona.

Es por lo tanto, una fraccion importante dentro del concepto de modelado de la logica, pues toda solicitud pasara por el motor de dinamismo, obteniendo si la solicitud hace referencia a una pagina firmada o por el contrario, se sale de lo normal (errores 600 y 700).

El arbol del controlador, es como sigue:
* A/index.php
* D/mydata
* D/hooks
* D/forms
* D/Dinamica
* D/assets
* D/admin
* D/apps

No quiero cargar mucho mas el esquema, pero para que se entienda la coherencia:
- mydata es donde estan todos los datos y la logica entre el modelo y la visualizacion. Osea, es donde preparo los archivos en formato JSON para que la parte front los renderice a su gusto.
- hooks es donde se establecen las seguridades para el intercambio de datos dentro de la logica modelo controlador.
- forms se gestiona la logica de formulario unico.
- Dinamica es donde se centralizan todas las peticiones de navegacion y el estado de la peticion de pagina. Hay tres conceptos: 
  *Entorno
  *Fallo
  *Seguridad
- assets se declaran las extensiones de las cuales se valdra el cliente y el servidor en caso de necesitar acceder a terceros.
- admin esta toda la logica del back end
- apps damos de alta las aplicaciones que se beneficiaran de esta gestion de navegacion.

Decir que, se sigue un esquema de jerarquias, asi, el index.php que esta en el raiz, es el archivo root, cualquier objeto o funcion que se declare en ese archivo, tendra repercusiones absolutas, no por su ruta, sino por su logica y no obstante se somete a las directrices de la seguridad. Lo absoluto es en relacion al MVC.