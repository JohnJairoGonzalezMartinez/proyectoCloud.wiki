Documentación Proyecto Microservicios y Cloud

- # Levantamiento de requisitos  
Para el levantamiento de requisitos se decide realizar un diagrama de Casos de uso. En este diagrama quedan plasmados los principales requisitos junto con los usuarios y una aproximación a la forma en que estos interactúan con el sistema. Dichos requisitos están orientados principalmente en la administración de diferentes recursos (servicios, usuarios, preguntas y reseñas, carrito de compras, compras, etc). Es pertinente especificar que los casos de uso que inician por "Administrar" se deben entender como consultar, actualizar y eliminar el recurso que especifican, esto se realiza para simplificar el diagrama mostrado a continuación:<br/><br/>
![](https://github.com/JohnJairoGonzalezMartinez/proyectoCloud/blob/master/Documentacion/Diagramas/Casos%20de%20Uso.jpg) 

- # Diseño de Componentes  
Al tratarse de una arquitectura de Microservicios es necesaria la especificación de servicios a través componentes que puedan funcionar de forma independiente. Estos componentes fueron diseñados pensando en los recursos que el sistema provee, además de otros componentes necesarios para el funcionamiento (punto de entrada, servicio de descubrimiento de servicios, servicio de autenticación). Los componentes identificados son los siguientes:  
1. MarketPlace: Punto de entrada al sistema, reúne todos las funcionalidades provistas y las ofrece a través de una API Rest que puede ser utilizada por los componentes clientes del sistema (no especificados) como los diferentes tipos de FrontEnds. Este componente reúne las funcionalidades expuestas por los otros componentes y redirige las solicitudes a los componentes indicados. 
2. Users: permite la administración de la información de usuarios (clientes, proveedores y futuros usuarios).
3. Authentication: permite que los usuarios se autentiquen ante el sistema con el fin de interactuar con los recursos de forma mas segura. También se encarga de administrar las sesiones de los usuarios con el fin de proveer una capa más de seguridad a la ya ofrecida por el sistema de tokens.
4. Services: se encarga de la administración (creación, actualización y eliminación) de productos (servicios) de transporte, alojamiento, alimentación, etc. por parte de los proveedores. Utiliza de forma 
5. SearchingServices: permite que los recursos dispuestos en el componente de Services puedan ser consultados bajo distintos criterios (por id, por proveedor, por una cadena de búsqueda, entre otros). Por razones de simplicidad este componente debe compartir una base de datos con el componente de Services, esto es profundizado más adelante en la sección de despliegue. A diferencia de los demás componentes que exponen sus servicios a través de API Rest este expone sus servicios a través de una API Soap
6. ShoppingCart: permite la administración del recuro de carrito de compras que facilita la selección de ítems de compra por parte de los clientes con el fin de facilitar el procesos de compra.
7. Shopping: se encarga de la manejar los temas transaccionales (para el alcance de este proyecto serán simulados) asociados a la compra de servicios de turismo por parte de los clientes. Por razones de simplicidad este componente debe compartir una base de datos con el componente de ShoppingCart, esto es profundizado más adelante en la sección de despliegue
8. Feedback: permite la administración de preguntas y reseñas que los usuarios realizan sobre los servicios ofrecidos junto con las respuestas de los proveedores de dichos servicios.
9. EurekaDiscoverService: permite que los otros componentes se puedan registrar ante él para facilitar el proceso de descubrimiento de servicios para que pueden ser llamados internamente por otros servicios.
<br/><br/>Estos componentes se representan en el siguiente diagrama de componentes:<br/><br/>
![](https://github.com/JohnJairoGonzalezMartinez/proyectoCloud/blob/master/Documentacion/Diagramas/Componentes.jpg)

# Despliegue  
Para poder poner en funcionamiento el sistema es necesario desplegar los componentes (anteriormente descritos) de forma tal que se garantice la correcta comunicación entre ellos. Por ello se ha decidido que es pertinente agrupar algunos componentes en servidores comunes con el fin de que la administración de datos se pueda llevar a cabo con mayor facilidad, teniendo en cuenta la relación y dependencia que tienen ciertos datos. La disposición del despliegue es la siguiente:
1. ProductsServer: este servidor agrupa los componentes encargados de los servicios de búsqueda y administración de servicios de turismo. Esto se realiza pensando en las estrategias necesarias para la búsqueda de productos y la cantidad de información que debe ser compartida por ambos servicios.
2. ShoppingServer: este agrupa los componentes de compras y carrito de compras, teniendo en cuenta la estrecha relación de la información usada por ambos componentes.
3. MarketPlaceServer: este servidor agrupa los componentes de MarketPlace (punto de entrada al sistema) y EurekaDiscoverService.En este caso se agrupan pensando en la disminución de costos, ya que aquí estos componentes ni siquiera requieren de una base de datos.
4. UsersServer: este servidor contiene únicamente al componente de Users y su respectiva base de datos
5. AuthenticationServer: este servidor contiene únicamente al componente de Authentication y su respectiva base de datos. A diferencia de los otros casos se decide que este componente no se junte con el componente de usuarios, pues la autenticación es un recurso con alta demanda por parte de otros servicios
6. FeedbackServer: este servidor contiene únicamente al componente de FeedBack (preguntas y reseñas) y su respectiva base de datos.<br/><br/>
A continuación se presenta el diagrama de despliegue inicial del sistema:<br/><br/>

![](https://github.com/JohnJairoGonzalezMartinez/proyectoCloud/blob/master/Documentacion/Diagramas/Despliegue.jpg)

# Datos  
Los datos requeridos por el sistema serán representados a través de objetos y clases, estos serán manipulados por el sistema y algunos de sus atributos, como los ids, serán relegados al motor de Base de Datos. El diagrama de clases que representa estos datos es el siguiente:<br/><br/>
![](https://github.com/JohnJairoGonzalezMartinez/proyectoCloud/blob/master/Documentacion/Diagramas/Clases.jpg)
<br/><br/>De este diagrama hay que mencionar que se han agrupado las clases de acuerdo al despliegue del sistema. Por otra parte, cabe resaltar que las relaciones de asociación representan anidamiento de datos dentro de las clases, mientras que las dependencias representan una relación indirecta que hay entre dichos datos, realizada a través de identificadores.

# Persistencia  
Para almacenar la información se ha seleccionado MongoDB como motor de Base de Datos no relacional para todos los componentes, teniendo una base de datos por servidor. La estructura de los datos almacenados es acorde a la presentada en el diagrama de clases, además se provee un [Schema Json](https://github.com/JohnJairoGonzalezMartinez/proyectoCloud/blob/master/Documentacion/MarketPlaceSchema.json) que especifica la forma en que los datos son presistidos dentro de la Base de Datos.
<br/>
# Documentacion API  
Para documentar de forma mas detallada cada operación de la API Rest ofrecida por cada uno de los componentes se ha utilizado un documento de [Excel](https://github.com/JohnJairoGonzalezMartinez/proyectoCloud/blob/master/Documentacion/Documentaci%C3%B3n%20API.xlsx), donde se especifica la URL de cada operación junto con las operaciones Http permitidas, junto con la estructura del Request Body que cada operación recibe (en caso de permitirlo), además de otros detalles como el requerimiento de Autenticación a través de JWT para cada operación y el tipo de respuesta que cada método retorna.
<br/>
# Cliente  
Por razones de alcance del proyecto no se contemplan desarrollos de FrontEnds, por lo que los clientes usados para probar el sistema serán Postman para los servicios Rest y SoapUI para el servicio Soap (searchingService). Se adjunta un ejemplo de pruebas usando [Postman](https://github.com/JohnJairoGonzalezMartinez/proyectoCloud/blob/master/Documentacion/pruebasPostman.json).