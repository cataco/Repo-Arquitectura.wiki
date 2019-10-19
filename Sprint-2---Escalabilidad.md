## Introducción

En este sprint nos enfocamos e diseñar una arquitectura que favorezca la escalabilidad. Para esto definimos un estilo y tácticas que se explican a continuación. Dado el enfoque, decidimos priorizar los ASRs relacionados con escalabilidad, buscando implementar un ASR de valor para el negocio pero que ademas representara un reto para poner a prueba la arquitectura diseñada. El ASR elegido es:

**ASR7**: Como vendedor, cuando el sistema opere en condiciones normales quiero poder registrar los pedidos de los productos para iniciar el proceso de entrega lo más rápido posible. La respuesta a este evento se debe dar en menos de un segundo con una carga inicial de 250 Transacciones (50 Peticiones de crear orden y 200 de consultar inventario) hasta 500 Transacciones (150 Peticiones de crear orden y 350 de consultar inventario) concurrentes durante 5 minutos.	

En la ejecución del sprint 2, llevamos a cabo un experimento para probar la eficiencia de los diseños propuestos y a continuación explicamos los detalles y conclusiones relacionados al sprint.

# Decisiones críticas de diseño (Puntos de sensibilidad)


# Estilos y tácticas de arquitectura 

## Estilo de Arquitectura seleccionado
Pensando en mantener un sistema capaz de tener componentes independientes para llevar a cabo sus responsabilidades, decidimos trabajar con un estilo de capas, en el que contamos con una capa de presentación, una de lógica de negocio y una de persistencia. Vemos potencial en este estilo, ya que al tener una capa de persistencia la cual identificamos como cuello d botella en el Sprint 1, vemos que podemos enfocar las tácticas asociadas a escalabilidad en esta capa.

## Tácticas de arquitectura utilizadas
En el Sprint 1 descubrimos que con el diseño propuesto, el punto de quiebre de la aplicación al recibir 500 o mas peticiones se encontraba en la capa de persistencia, ya que el servidor de base de datos no soportaba tantas peticiones simultaneas. Por esta razón, decidimos que para llegar a nuestra meta de escalabilidad debemos enfocar nuestra táctica en este componente. La táctica que identificamos como apropiada es Reducir la contienda a través de replicación. Pensamos en aplicarla a nivel de base de datos, ya que este es el recurso compartido que genera contienda en nuestra arquitectura actual. Pensamos en una estrategia CQRS, con la que planeamos manejar mas de una instancia de la base de datos, y separar las instancias que soportan consultas de las que soportan inserción de datos, para que de esta forma podamos favorecer la escalabilidad al momento de consultar o crear datos. 

## Modelos y vistas diseñadas durante el sprint
A continuación presentamos los modelos diseñadas para el sprint:

## Vista de contexto
El modelo de contexto se mantiene como lo presentamos anteriormente, con las mismas relaciones.  Seguimos contemplando los 4 roles propuestos inicialmente, pero para este Sprint el foco esta principalmente en el vendedor, quien se conectara al nuevo ERP por medio de una aplicación móvil o por peticiones http en un explorador. Esta conexión pasa por un componente de autenticación que garantiza la seguridad del sistema. 

Se consumen servicios de tres aplicaciones externas:

Facturación electrónica:
Tercerización para generar facturas con las normativas que exige el país para este ejercicio
Catalogo de productos de fabricantes
Le permite al encargado de compras conectarse con los ERPs de los vendedores para consultar los productos, en caso que el vendedor no tenga servicios de productos expuestos, el proceso se realiza manualmente.
Analítica y reportes
Se usan herramientas y modelos descriptivos y predictivos para generar reportes y hacer inteligencia de datos.

El principal cambio en este modelo, se encuentra en el componente de Base de datos, ya que anteriormente definimos una sola instancia de esta para atender todas las peticiones del ERP, pero dado a la táctica de replicar los componentes de contienda, modificamos el modelo, segregando la base de datos en 3 instancias:
* 2 instancias encargadas de atender consultas de lectura de datos
* 1 instancia encargada de atender consultas de inserción o de datos
Lo anterior, con el fin de mejorar el rendimiento de la capa de persistencia al hacer que se distribuyan las peticiones en 3 instancias diferentes y así evitar que el servidor de base de datos falle (como lo vimos en el experimento anterior)

Cabe mencionar, que al aplicar esta táctica debemos también asegurar una forma de mantener estas instancias sincronizadas.

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Sprint2-Escalabilidad/contexto.PNG)

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Sprint2-Escalabilidad/contexto-convenciones.PNG)

## Vista funcional


### Modelo de Capas
Seguimos usando el modelo de capas donde se puede visualizar los diferentes tipos de peticiones realizadas desde la capa de presentación del cliente los cuales en la capa de negocios se establecerá el artefacto que hará el manejo de las colas de solicitudes.

De igual manera, tendrá el artefacto que hará el manejo de los reportes, usando la consulta a base de datos y realizará y aplicará todos los modelos predictivos y descriptivos relacionados con la analítica de datos y la táctica **(CQRS)** que hace la separación de las operaciones que leen datos con las operaciones que actualizan datos, usando intefaces separadas.

![Capas](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Sprint2-Escalabilidad/Layers.png)

En la siguiente imagen se presenta el modelo de componentes en donde vemos la interacción entre los componentes que conforman el sistema. Incluimos un componente de pasarela de pago. Si bien no es un elemento que vayamos a implementar si es uno con el que nuestro sistema va a interactuar. Ese componente expone una interfaz que algunos de los componentes de nuestro sistema van a consumir.

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%209%20-%20Grupal%20semana%209/ComponentDiagram.png)

## Vista de Despliegue

Para la vista de despliegue se selecciona un modelo de aplicación, el cual visualiza los entornos donde estarán asignados cada uno de los nodos y artefactos que se comunican en los procesos de la aplicación del ERP.

En el modelo se observa los tipos y características de servidores donde están alojados tanto la base de datos como la aplicación, así como tambien los protocolos de comunicación y dispositivos (endpoint) clientes. En este caso se incluye el balanceador de carga que permite dividir la carga en los servidores de aplicación y la táctica o patrón Command and Query Responsibility Segregation **(CQRS)** que hace la separación de las operaciones que leen datos con las operaciones que actualizan o escriben datos, usando intefaces separadas.
**Modelo de aplicación**
![Despliegue](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Sprint2-Escalabilidad/Despliegue.png)
## Vista de Información
### Modelo Entidad Relación



### Modelo de Flujo de Datos 


## Vista de Concurrencia



# Resultados Sprint 2 
## ¿Cómo fueron resueltas las situaciones complejas de diseño?


## Diseño de la experimentación realizada para validar las decisiones de diseño

Para validar las decisiones de diseño, se partió del objetivo de atender la métrica de escalabilidad propuesta en el ASR7. Para llevar a cabo el experimento, decidimos implementar 1 nuevo servicio REST (POST) y usar uno de los servicios GET implementados para el experimento anterior. 

La propuesta para simular dichas peticiones consiste en mezclar los tipos de peticiones usados para probar. Ya que para la latencia hablamos de una carga inicial y una final, esta es la forma en que generamos dichas peticiones:
* **Carga Inicial**:250 Peticiones, distribuidas así:
- 50 Peticiones POST, que crean una nuevo pedido. Esta operación depende de 5 6 tablas en la BD, por lo que representa una transacción de mayor reto.
- 200 Peticiones GET: consulta de inventario de un producto. Al ser solo consulta, se considera una transacción mas ligera.
* **Carga Final**: 5000 Peticiones, distribuidas así:
- 150 Peticiones POST, que crean una nuevo pedido. Esta operación depende de 5 6 tablas en la BD, por lo que representa una transacción de mayor reto.
- 250 Peticiones GET: consulta de inventario de un producto. Al ser solo consulta, se considera una transacción mas ligera.

El objetivo final del experimento es lograr probar la escalabilidad antes y después de aplicar la tacita para revisar si el resultado es el esperado. 

### Pasos para hacer la primera parte del experimento (sin aplicar tácticas): 

1. Se adecua una maquina ubuntu como servidor de base de datos usando como gestor mysql.
2. Se implementan los servicios REST usando python y django y sincronizando el modelo con las tablas en la Base de datos. 
3. Se insertan algunos datos en la base de datos para probar en maquinas locales que los servicios funcionan como se espera.
4. En una de las maquina virtuales se despliega un balanceador de carga
5. Se configuran 2 maquinas virtuales mas, con Python y Django. En estas se despliegas cuatro instancias de la 
aplicación (2 instancias por maquina). 
6. Se configura el balanceador con las cuatro instancias desplegadas. Como se ve en la imagen (en esta no estan corriendo las instancias):
![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Sprint%201%20-%20Latencia/Balanceador.PNG)
7. Configuramos JMeter para hacer las pruebas de 250 peticiones (GET y POST simultaneos), apuntando a una de las maquina con la aplicación desplegada y registramos los resultados.

### Imágenes de la configuración de JMeter

Estructura general de las pruebas: 

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%209%20-%20Grupal%20semana%209/configJmeterSinTactica.PNG)

En la siguiente imagen se puede apreciar la forma en que configuramos la cantidad de usuarios que van a realizar peticiones GET. Los usuarios se irán incrementando a lo largo de 1 minuto 30 hasta alcanzar 300 usuarios por segundo los cuales se mantendrán durante 5 minutos y luego se irán apagando aproximadamente en 40 segundos.

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%209%20-%20Grupal%20semana%209/configJmeterSinTacticaGETS.PNG)

En esta imagen se muestra la configuración de los usuarios que van a hacer peticiones POST. Para este caso se van a generar hasta 200 peticiones por segundo. Esos 200 usuarios se generarán a lo largo del mismo tiempo que para los usuarios GET (1 minuto y 30).

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%209%20-%20Grupal%20semana%209/configJmeterSinTacticaPOSTS.PNG)

Estas dos configuraciones nos dan un total de 500 usuarios repartidos entre peticiones GET y POST. Los cuales vamos a mantener durante 5 minutos. Con lo cual estaremos probando la capacidad de la arquitectura de aumentar la cantidad de usuarios hasta llegar al límite que el negocio necesita.

### Pasos para hacer la segunda parte del experimento (aplicando tácticas): 
1. Se adecuan las maquinas con los nodos de Base de datos. **TODO**
2. Manteniendo el mismo balanceador de carga, se despliega la aplicación ... **TODO **
3. Configuramos JMeter para hacer las pruebas de 500 peticiones (GET y POST simultaneos), apuntando a una de las maquina con la aplicación desplegada y registramos los resultados.
4. Comparamos y analizamos resultados para conclusiones finales.

### Factores que pueden influir en los resultados:
* Debemos tener en cuenta que la hora y la velocidad del Internet (desde donde corre JMeter) pueden generar variaciones en los resultados de latencia.
* Las pruebas las ejecutamos en nuestras maquinas locales, conectados por medio de VPN. Esto también puede influir en el resultado de latencia.

# Código e Infraestructura usados para el experimento
El código fuente se encuentra en el [repositorio de Git](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05). La documentación de los servicios implementados se encuentra en la [Wiki](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/wiki/Endpoints-Doc).

En cuanto a la infraestructura, usamos las maquinas virtuales de Ubuntu disponibles e la universidad. Las maquinas las usamos de la siguiente manera:
* Para desplegar 2 instancias de la aplicación: maquina con IP 172.24.41.133
* Para desplegar balanceador de carga y dos instancias de la aplicación:  maquina con IP 172.24.41.84
* Para desplegar la base de datos y sus nodos: maquina con IP 172.24.41.151 y maquina con IP 172.24.41.149

La ejecución de las pruebas se hizo con JMeter desde maquinas locales fuera de la universidad, usando la VPN.

# Resultado de los experimentos

## Primera Parte: Experimento Antes de Aplicar Tácticas
A continuación se agregan algunas gráficas que muestran el desempeño actual de la arquitectura. (No se ha aplicado ningún tipo de táctica para beneficiar la escalabilidad de nuestra arquitectura). Todo el rpeorte generado con datos puede verse descargando el archivo [escalabilidad.html.zip.](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Sprint2-Escalabilidad/escalabilidad.html.zip) 

En esta gráfica vemos el número de peticiones por segundo que llegan a nuestro sistema. 

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%209%20-%20Grupal%20semana%209/flotHitsPerSecondSinTacticas.png)

La siguiente gráfica muestra la proporción de peticiones que recibieron respuesta y las que no. 

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%209%20-%20Grupal%20semana%209/piePeticionesSinTacticas.PNG)

Tiempo de respuesta vs Número de threads activos enviando peticiones

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%209%20-%20Grupal%20semana%209/flotTimesVsThreadsSinTacticas.png)

Tiempo de respuesta a lo largo de todo el tiempo de duración de la prueba

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%209%20-%20Grupal%20semana%209/flotResponseTimesOverTimeSinTacticas.png)

En la siguiente gráfica se ve La latencia a lo largo del tiempo de toda la prueba

![](https://github.com/MISO-4206/proyecto-grupo-5-201920-repo-g05/blob/master/extra/Entrega%20Virtual%209%20-%20Grupal%20semana%209/flotLatenciesOverTimeSinTacticas.png)

Al final del experimento esperamos que todas las peticiones tengan respuesta y que todas cumplan con el límite de tiempo establecido por el atributo de calidad de escalabilidad ya que debemos aumentar nuestro número de peticiones sin que se vea afectado el rendimiento de la aplicación. En general la arquitectura tuvo buenos tiempos de respuesta para las peticiones que pudo atender satisfactoriamente. De nuevo, como mencionamos anteriormente, al final del experimento esperamos responder todas las peticiones de manera satisfactoria en los tiempos establecidos.

## Segunda Parte: Experimento Después de Aplicar Tácticas

# Análisis de resultados e Impacto en la arquitectura
* Como resultado de la primera parte del experimento pudimos observar que antes de aplicar la táctica de escalabilidad muchos de los request realizados fallaron y no recibieron respuesta, por lo tanto en ese aspecto, falla nuestro sistema respecto a la escalabilidad esperada. Adicionalmente, cuando se tenían mas de 200 Threads activos vemos varios picos de tiempo de respuesta que superan el segundo de respuesta (planteado por el ASR).

# Acciones tomadas (si aplica) en la arquitectura a partir de los resultados obtenidos 


# Aspectos que no han funcionado correctamente en el equipo de trabajo y los planes de corrección
* Aun falta mejorar la comunicación y responder al equipo mas efectivamente

# Aspectos que funcionaron bien en el grupo de trabajo 
* Se noto mayor compromiso por parte de todos los integrantes y planeación del trabajo
