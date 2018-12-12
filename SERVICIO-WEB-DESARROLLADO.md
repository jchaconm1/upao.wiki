## ESQUEMA DEL ESCENARIO DE ACTUACIÓN

<p align="center"><a href="https://imgur.com/Gki2YPV"><img src="https://i.imgur.com/Gki2YPV.jpg" title="source: imgur.com" /></a></p>

#### 1.1 ARQUITECTURA DE LA APLICACION

<div class="text-justify"><p>A continuación, se muestra cuáles son las tecnologías utilizadas en nuestro proyecto, donde nuestra aplicación Android se pondrá en contacto con nuestro servicio web, el cual, estará desplegado sobre un servidor Apache Tomcat. Será este servicio
web quien realice las consultas a nuestra base de datos MySQL. Además, nuestra aplicación obtendrá las imágenes de un servidor externo como comentamos en la subsección correspondiente31. Para dicha explicación, nos apoyaremos en una ilustración ya utilizada, pero la usaremos para indagar en cómo el servicio web trabaja sobre esa arquitectura.</p></div>

<p align="center"<a href="https://imgur.com/pNzmtrc"><img src="https://i.imgur.com/pNzmtrc.jpg" title="source: imgur.com" /></a></p>


*  Nuestra aplicación Android envía un mensaje HTTP hacia nuestro servicio web, indicando la URI donde se encuentra el recurso que va a consumir. La petición puede ser de dos tipos (GET o POST). Además, la información que transmitamos podrá viajar tanto en un objeto del tipo JSON, como en texto plano.


*  El servicio web identifica por medio de la URI, el recurso que se va a utilizar, además de los parámetros, en el caso de que la petición incluya algunos.


*  El propio recurso web, se pondrá en contacto con la base de datos y, obtendrá la información de ella. Tras esto, construye la respuesta de dos formas diferentes.

   - Usando una clase POJO, que se serializa automáticamente, para generar una respuesta HTTP que contiene el objeto tipo JSON32 y, en algunos casos, un array tipo JSON.

   - Generando una respuesta HTTP que contenga la información en un texto plano.

*   Envía la repuesta HTTP a la aplicación, que se encargará de procesarla adecuadamente y, de la que podrá obtener un array u objeto tipo JSON, pero también una cadena de texto. (Ésta última, se suele usar para indicar el estado del servicio web tras las operaciones y notificar que ha habido algún tipo de error o por lo contrario que todo ha ido Correctamente).

 - En el caso de que hayamos solicitado un recurso del tipo imagen, y como dijimos en la subsección 1.3.3, la información que llega al dispositivo móvil es la dirección web dónde tiene que pedir ese recurso.

#### 1.2 COMUNICACIÓN CON EL SERVICIO WEB

<div class="text-justify"><p>A continuación, vamos a exponer como nuestra aplicación realiza la comunicación con el servicio web por medio de peticiones HTTP. Distinguiremos qué tipos de
peticiones nos van a hacer falta para cubrir la necesidad de la aplicación, clasificaremos las URIs33 de nuestro servicio web en función del tipo de petición web que consuman. Relacionaremos estas URIs con los métodos del servicio web a los que están asignadas.
Y para terminar, explicaremos mediante un diagrama de secuencia los casos que se pueden registrar en nuestra aplicación.

La comunicación de la aplicación con nuestro servicio web se hace a través de RESTful, para dicha comunicación se van a usar dos tipos de peticiones:</p></div>

*  GET: Para consultar y obtener recursos.

*  POST: Para crear recursos.


#### 1.3  PETICIONES GET

<div class="text-justify"><p>Para entender cómo procede nuestro servicio ante una petición GET, estableceremos un contexto que se definirá a continuación.


Nos situamos en el proceso de registro de usuario, en el cual, lo primero que se debe hacer es comprobar que ningún campo “sensible” esté ya registrado en nuestra base de datos. Para ello, nuestra aplicación realizará una petición GET con la URL “/db” hacia nuestro servicio web.</p></div>

<p align="center"<a href="https://imgur.com/gnMMTGH"><img src="https://i.imgur.com/gnMMTGH.jpg" title="source: imgur.com" /></a></p>


#### 1.4  PETICIONES GOT

<div class="text-justify"><p>Para entender cómo procede la nuestro servicio ante una petición POST,estableceremos un contexto que se definirá a continuación. 

Nos situamos en el proceso de configuración del servicio web, en el cual, se ofrece al usuario la posibilidad de especificar el valor de aquellos parámetros de configuración a los que está sometido nuestro servicio. Ellos son:</p></div>

*  Dirección IP del servidor donde están desplegado nuestros servicios.

*  Dirección de correo del cliente email que usa nuestro servicio web para el reenvío
de las contraseñas.

*  Puerto SMTP del cliente Gmail que usamos.

*  Token de seguridad que permite el uso de nuestro cliente Gmail en el servicio
web.

El funcionamiento que deberá de seguir la aplicación es el siguiente:

*  Consultará, por medio de la clase Android “SharedPreferences”, al sistema los
parámetros que hemos comentado anteriormente y los mostrará por pantalla, donde el usuario podrá comprobar si necesitan configurarse.

*  En caso afirmativo, el usuario podrá modificarlos usando la interfaz gráfica y
guardar las nuevas preferencias, como vemos en la Figura 31.

*  Se generará un objeto JSON con la nueva información “útil” de configuración y,
se genera la petición POST.

 - Debemos de tener en cuenta que sólo almacenaremos los parámetros que necesite nuestro servicio web. Dicho esto, queda excluida la dirección IP.

 - Se indicará la URI que nos conduzca hacia el método que queramos ejecutar. En este caso, la URI es “https://yerkoveralezama.000webhostapp.com/miBandServicio/obtener_datos_personales.php” y "https://yerkoveralezama.000webhostapp.com/miBandServicio/obtener_datos.php". El servicio web identificará la URL “



<p align="center"<a href="https://imgur.com/j42rmat"><img src="https://i.imgur.com/j42rmat.jpg" title="source: imgur.com" /></a></p>