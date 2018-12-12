# ESPECIFICACIONES TÉCNICAS DEL SISTEMA

<div class="text-justify"><p>Los requisitos que se mostrara nos brindara información de como se comportara el sistema en su totalidad y las funcionalidades. enfocado tanto para el cliente como al equipo de desarrollo</p></div>

## 1.1 INDICE CON LOS ACTORES

-----------------------------------------
Código|Actores|Descripción|
------|---------------------|------------
|ACT-001|Usuario de Aplicación|Encargado de usar la aplicación. Será la persona que lleve la Xiaomi MiBand 2.
|ACT-002|Gestor de datos|Encargado de gestionar los datos. Será la persona que tenga acceso a los datos recogidos por la Aplicación.|
|ACT-003|SQLITE|Base de datos donde se guardarán los datos recogidos de la Aplicación..|
|ACT-004|SmartBand|Dispositivo que generará los datos.|
-----------------------------------------

## 1.2 REQUISITOS GENERALES

---------------------
RGen-01 |Detectar SmartBand MiBand2|
------------|---------
|Versión|1.0
|Descripción|La aplicación Android deberá detectar las SmartBand MiBand2 cercanas al dispositivo móvil mediante Bluetooth BLE.
|Prioridad|Esencial
----------------------

---------------------
RGen-02 |Información del Usuario|
------------|---------
|Versión|1.0
|Descripción|La aplicación Android deberá preguntar la información del usuario que está utilizando la aplicación cuando este registre una pulsera.
|Prioridad|Esencial
----------------------

---------------------
RGen-04 |Conexión SmartBand MiBand2|
------------|---------
|Versión|1.0
|Descripción|La aplicación Android deberá ser capaz de realizar la conexión mediante BLE con la pulsera
|Prioridad|Esencial
----------------------

---------------------
RGen-05 |Mediciones|
------------|---------
|Versión|1.0
|Descripción|La aplicación Android deberá tener una opción de ver las mediciones actuales (frecuencia cardíaca y pasos diarios) manualmente.
|Prioridad|Esencial
----------------------

---------------------
RGen-06 |Monitorización sesión de entrenamiento|
------------|---------
|Versión|1.0
|Descripción|La aplicación Android deberá tener una opción de monitorización automática de medidas en una sesión de entrenamiento
|Prioridad|Esencial
----------------------

---------------------
RGen-07 |Exportación a BD SQLITE|
------------|---------
|Versión|1.0
|Descripción|La aplicación Android deberá exportar la información recogida de la pulsera, tanto de mediciones como de entrenamiento a la BD SQLITE.
|Prioridad|Esencial
----------------------

---------------------
RGen-08 |Detectar nueva smartband conectada al Sistema|
------------|---------
|Versión|1.0
|Descripción|La aplicación web deberá notificar la adición de una nueva pulsera a la aplicación.
|Prioridad|Esencial
----------------------

---------------------
RGen-09 |Acceso a los datos de la aplicación Android|
------------|---------
|Versión|1.0
|Descripción|La aplicación web deberá poder acceder a todos los datos de la aplicación Android.
|Prioridad|Esencial
----------------------

---------------------
RGen-10 |Actualización de datos|
------------|---------
|Versión|1.0
|Descripción|La aplicación web deberá actualizar automáticamente los datos recogidos de la aplicación Android.
|Prioridad|Esencial
----------------------

---------------------
RGen-11 |Mostar visualmente los datos recogidos|
------------|---------
|Versión|1.0
|Descripción|La aplicación web deberá mostrar visualmente los datos recogidos de la aplicación Android.
|Prioridad|Esencial
----------------------

<div class="text-justify"><p>En el desarrollo de este proyecto han intervenido el docente a cargo del curso como apoyo fundamental y mi persona en la parte de implementación y desarrollo.</p></div>


## 1.3 CASOS DE USO

<div class="text-justify"><p>Los casos de uso Describen como se utilizará el sistema a desarrollar por sus futuros usuarios.</p></div>

---------------------
CaU-001|Detectar MiBand2|
------------|---------
|Precondición|El Bluetooth del dispositivo debe estar activado.
|Descripción|El sistema deberá detectar todas las Xiaomi MiBand 2 que estén a su alcance
|Postcondición|Después de detectar la pulsera, debemos emparejarla.
----------------------

---------------------
CaU-002|Emparejar MiBand2|
------------|---------
|Precondición|El sistema debe haber detectado la pulsera.
|Dependencias| * CaU-001: Detectar MiBand2
|Descripción|Una vez detectada la pulsera, Estableceremos el emparejamiento.
|Postcondición|Cuando la pulsera vibre debemos pulsarla para un correcto emparejamiento.
----------------------

---------------------
CaU-003|Recoger datos de frecuencia cardíaca|
------------|---------
|Precondición|La pulsera debe estar emparejada y activa.
|Descripción|El sistema deberá recoger la frecuencia cardíaca actual y mostrarlo en la aplicación.
|Dependencias| * CaU-001: Detectar MiBand2 <P> * CaU-002: Emparejar MiBand2
|Postcondición|No procede.
----------------------

---------------------
CaU-004|Recoger pasos diarios|
------------|---------
|Precondición|La pulsera debe estar emparejada y activa.
|Descripción|El sistema deberá recoger los pasos actuales y mostrarlo en la aplicación
|Dependencias|<p> * CaU-001: Detectar MiBand2 <P> * CaU-002: Emparejar MiBand2
|Postcondición|No procede.
----------------------

---------------------
CaU-005|Activar monitorización entrenamiento personal|
------------|---------
|Precondición|<p> * La pulsera debe estar emparejada y activa. <p> * Los datos personales deben de estar completamente rellenos.
|Descripción|El sistema deberá monitorizar un entrenamiento personal: <p> 1. Se activará el cronómetro <p> 2. Cada 20 segundos se realizarán mediciones de pulso y pasos <p> 3. Con esos datos, calcularemos las calorías quemadas hasta ese
momento.
|Dependencias|<p> * CaU-001: Detectar MiBand2 <P> * CaU-002: Emparejar MiBand2
|Postcondición|No procede.
----------------------

---------------------
CaU-006|Desactivar monitorización entrenamiento personal|
------------|---------
|Precondición|<p> * La pulsera debe estar emparejada y activa. <p> * Los datos personales deben de estar completamente rellenos.
|Descripción| <p> 1. Se activará el cronómetro <p> 2. Se dejarán de tomar mediciones. <p> 3. Se borrarán los datos anteriormente calculados.
|Dependencias| * CaU-001: Detectar MiBand2 <P> * CaU-002: Emparejar MiBand2
|Postcondición|No procede.
----------------------

---------------------
CaU-007|Mostrar gráfica de frecuencia cardíaca|
------------|---------
|Precondición|<p> * La pulsera debe estar emparejada y activa. <p> * Los datos personales deben de estar completamente rellenos. <p> * La sesión de entrenamiento debe estar activada
|Descripción|El sistema debe mostrar una gráfica con los datos de frecuencia cardíaca tomados durante el entrenamiento.
|Dependencias|<p> * CaU-001: Detectar MiBand2 <p> * CaU-002: Emparejar MiBand2 <p> * CaU-005: Activar monitorización de entrenamiento
|Postcondición|No procede.
----------------------

---------------------
CaU-008|Guardar datos en La BD SQLITE|
------------|---------
|Precondición|<p> * La pulsera debe estar emparejada y activa. <p> * Los datos personales deben de estar completamente rellenos. <p> * La sesión de entrenamiento debe estar activada o haber tomado
mediciones manuales.
|Descripción|El sistema debe mostrar una gráfica con los datos de frecuencia cardíaca tomados durante el entrenamiento.
|Dependencias| <p> * CaU-001: Detectar MiBand2 <p> * CaU-002: Emparejar MiBand2 <p> * CaU-005: Activar monitorización de entrenamiento. <p> * CaU-003: Recoger datos de frecuencia cardíaca.  <p> * CaU-004: Recoger pasos diarios
Postcondición|No procede.
----------------------

---------------------
CaU-009|Recoger datos en La BD SQLITE|
------------|---------
|Precondición|<p> * Se deben haber medido datos con anterioridad desde la aplicación Android. <p> * El dispositivo que presente la aplicación web debe tener conexión a Internet.
|Descripción|El sistema deberá recoger los datos del context bróker para así mostrarlos en la aplicación web
|Dependencias| 
Postcondición|No procede.
----------------------

---------------------
CaU-010|Visualizar datos recogidos|
------------|---------
|Precondición|<p> * Se deben haber medido datos con anterioridad desde la aplicación Android. <p> * El dispositivo que presente la aplicación web debe tener conexión a Internet.
|Descripción|El sistema deberá visualizar los datos que se recojan del context broker
|Dependencias| * CaU-009. Recoger datos en La BD SQLITE.
Postcondición|No procede.
----------------------

## DIAGRAMAS

<p align="center"><a href="https://imgur.com/nNsMYlZ"><img src="https://i.imgur.com/nNsMYlZ.jpg" title="source: imgur.com" /></a></p>


<p align="center"><a href="https://imgur.com/6hQHcqR"><img src="https://i.imgur.com/6hQHcqR.jpg" title="source: imgur.com" /></a></p>


#### 1.3.1 REQUISITOS FUNCIONALES

<div class="text-justify"><p>Los requisitos funcionales que se han identificado a partir de los requisitos
generales y de los casos de uso. </p></div>

#### 1.3.2 REQUISITOS NO FUNCIONALES

<div class="text-justify">Los requisitos de información deben contener información que debe almacenar el sistema para poder ofrecer la funcionalidad descrita en los casos de uso del sistema o en otros requisitos.</p></div>

---------------------
RFInfo-01|Estructura base de datos local de aplicación Android|
------------|---------
|Versión|1.0
|Descripción|La aplicación Android debe disponer de una base de datos local en la que se recojan los datos medidos durante un día.
|Prioridad|Esencial.
----------------------

---------------------
RFInfo-02|Información del usuario|
------------|---------
|Versión|1.0
|Descripción|El sistema dispondrá de la siguiente información relativa al usuario: <p> * Nombre. <p> * Genero. <p> * Peso. <p> * Edad. <p> * Adicional.
|Prioridad|Esencial.
----------------------

---------------------
RFInfo-03|Estructura base de datos de la aplicación web|
------------|---------
|Versión|1.0
|Descripción|La base de datos hará uso de cuatro tablas donde se recogerá información relativa a: <p> * Información del Usuario. <p> * Mediciones. <p> * Entrenamiento. <p> * Histórico de Mediciones.
|Prioridad|Esencial.
----------------------

#### 1.3.3 REQUISITOS FUNCIONALES DE REGLAS DE NEGOCIO

<div class="text-justify"><p>Los requisitos de reglas de negocio especifican qué reglas de negocio debe respetar el sistema, evitando que se incumpla durante su funcionamiento.</p></div>

---------------------
RFRNego-01  |El usuario debe actuar manualmente antes de recoger el pulso en la aplicación Android|
------------|---------
|Versión|1.0
|Descripción|Antes de poder automatizar la monitorización del pulso, el usuario deberá tomar el pulso desde la pulsera manualmente.
|Prioridad|Esencial.
----------------------

---------------------
RFRNego-02  |Dos usuarios no podrán conectarse a la misma pulsera simultáneamente.|
------------|---------
|Versión|1.0
|Descripción|El sistema deberá respetar que dos usuarios no se conecten a la misma pulsera a la misma vez
|Prioridad|Esencial.
----------------------

---------------------
RFRNego-03  |El usuario no debe actualizar la página web para que se recarguen los datos.|
------------|---------
|Versión|1.0
|Descripción|El sistema se comporta de tal forma que los datos se recargarán automáticamente.
|Prioridad|Esencial.
----------------------

---------------------
RFRNego-04  |La aplicación web podrá visualizarse desde varias pantallas simultáneamente.|
------------|---------
|Versión|1.0
|Descripción| El sistema podrá soportar la visualización de datos desde varias pantallas simultáneamente.
|Prioridad|Esencial.
----------------------

#### 1.3.4 REQUISITOS FUNCIONALES DE CONDUCTA

<div class="text-justify"><p>los requisitos de conducta se incluyen aquellos comportamientos que no se hayan especificado mediante los casos de uso del sistema.</p></div>

---------------------
RFCond-01|La aplicación Android deberá mostrar dos opciones de actuación|
------------|---------
|Versión|1.0
|Descripción| El sistema deberá mostrar dos opciones de actuación: <p> * Opción de medir datos actuales. <p> * Opción de entrenamiento en el cual monitorizamos nuestros datos durante un cierto tiempo.
|Prioridad|Esencial.
----------------------

---------------------
RFCond-02|La aplicación web deberá mostrar los datos de tantas opciones de actuación como tenga la aplicación Android|
------------|---------
|Versión|1.0
|Descripción| La aplicación web deberá mostrar los datos recogidos de todas las opciones de actuación que tenga la aplicación Android.
|Prioridad|Esencial.
----------------------

---------------------
RFCond-03|La aplicación web deberá generar un gráfico con las mediciones de pulso realizadas durante un día|
------------|---------
|Versión|1.0
|Descripción| La aplicación web deberá generar un gráfico con las mediciones del pulso realizadas durante un día.
|Prioridad|Esencial.
----------------------

##  1.4 REQUISITOS NO FUNCIONALES

####  1.4.1 REQUISITOS NO FUNCIONALES DE FIABILIDAD

<div class="text-justify"><p>Los requisitos de fiabilidad establecen los niveles que debe cumplir el sistema a desarrollar en aspectos como recuperabilidad y tolerancia a fallos.</p></div>

---------------------
RNFFiab-01|El sistema deberá tardar un máximo de 10 minutos para la recuperación tras una caída.|
------------|---------
|Versión|1.0
|Descripción| El sistema deberá iniciarse en un periodo de 10 minutos tras una caída, ya sea por razones externas (corte de la corriente eléctrica) o internas (desconexión por error humano).
|Prioridad|Esencial.
----------------------

---------------------
RNFFiab-02|El sistema no podrá estar inaccesible más de 1 hora al mes.|
------------|---------
|Versión|1.0
|Descripción|El sistema deberá estar accesible 24h, con un máximo de caídas por motivos de software de 1h al mes.
|Prioridad|Esencial.
----------------------

---------------------
RNFFiab-03|Los datos recogidos por la pulsera no se podrán modificar|
------------|---------
|Versión|1.0
|Descripción|El sistema deberá impedir las modificaciones en los datos recogidos por la pulsera.
|Prioridad|Esencial.
----------------------

####  1.4.2 REQUISITOS NO FUNCIONALES DE USABILIDAD

<div class="text-justify"><p>Los requisitos de usabilidad establecen los niveles que debe cumplir el sistema a desarrollar en aspectos como facilidad de aprendizaje, comprensión, operatividad y atractividad.</p></div>

---------------------
RNFUsab-01|El sistema deberá permitir en el 75% de las veces que con un máximo de 5 clicks sea suficiente para llegar a la información deseada|
------------|---------
|Versión|1.0
|Descripción|La totalidad del sistema deberá estar disponible con un máximo de 5 clicks desde la pantalla de inicio.
|Prioridad|Esencial.
----------------------

---------------------
RNFUsab-02|El sistema solo estará disponible en español|
------------|---------
|Versión|1.0
|Descripción|El único idioma disponible será el español.
|Prioridad|Esencial.
----------------------

####  1.4.3 REQUISITOS NO FUNCIONALES DE EFICIENCIA

<div class="text-justify"><p>Los requisitos de eficiencia establecen los niveles que debe cumplir el sistema a desarrollar en aspectos como tiempo de respuesta.</p></div>

---------------------
RNFEfic-01|El sistema deberá tener un tiempo de respuesta inferior a 5 segundos|
------------|---------
|Versión|1.0
|Descripción|Una vez clicada una herramienta concreta, el sistema deberá ser capaz de cambiar de interfaz en un máximo de 5 segundos.
|Prioridad|Esencial.
----------------------

####  1.4.4 REQUISITOS NO FUNCIONALES DE MANTENIBILIDAD

<div class="text-justify"><p>Los requisitos de mantenibilidad establecen los niveles que debe cumplir el sistema a desarrollar en aspectos como estabilidad, facilidad de análisis, facilidad de cambio y facilidad de pruebas.</p></div>

---------------------
RMant-01|El código fuente que se implemente deberá cumplir las recomendaciones de la IEEE|
------------|---------
|Versión|1.0
|Descripción|El código que se implemente deberá adaptarse a los estándares con el fin de facilitar su entendimiento a los encargados de mantener el código.
|Prioridad|Esencial.
----------------------

####  1.4.5 REQUISITOS NO FUNCIONALES DE PORTABILIDAD

<div class="text-justify"><p>Los requisitos de portabilidad establecen los niveles que debe cumplir el sistema a desarrollar en aspectos relacionados con la escalabilidad.</p></div>

---------------------
RPorta-01|La aplicación deberá evitar el uso de software propietario|
------------|---------
|Versión|1.0
|Descripción|Con el fin de evitar un exceso de presupuesto, el sistema deberá apoyarse en software libre cuando no pueda implementar alguna herramienta
|Prioridad|Esencial.
----------------------

##  1.5 DIAGRAMAS DE ACTIVIDAD

<div class="text-justify"><p>Los requisitos de portabilidad establecen los niveles que debe cumplir el sistema a desarrollar en aspectos relacionados con la escalabilidad.</p></div>

<p align="center"><a href="https://imgur.com/yRJiByX"><img src="https://i.imgur.com/yRJiByX.jpg" title="source: imgur.com" /></a></p>


####  1.5.1 DIAGRAMAS DE ACTIVIDAD PARA APLICACIÓN ANDROID

<p align="center"><a href="https://imgur.com/MX0o8bs"><img src="https://i.imgur.com/MX0o8bs.jpg" title="source: imgur.com" /></a></p>

####  1.5.2 DIAGRAMAS DE ACTIVIDAD PARA APLICACIÓN WEB

<p align="center"><a href="https://imgur.com/t6uTZY9"><img src="https://i.imgur.com/t6uTZY9.jpg" title="source: imgur.com" /></a></p>

##  1.6 PROTOTIPOS

<div class="text-justify"><p>Atendiéndose a los casos de usos y las especificaciones anteriormente mencionados, es aconsejable realizar un prototipo de las aplicaciones.</p></div>

####  1.6.1 PROTOTIPOS DE LA APLICACIÓN ANDROID

<div class="text-justify"><p>A continuación, se muestran los prototipos de las pantallas de la aplicación.</p></div>

<p align="center"><a href="https://imgur.com/VpKVeix"><img src="https://i.imgur.com/VpKVeix.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p>Según el prototipo, la pantalla principal de la aplicación sería similar a la Ilustración 9, donde tenemos tres opciones; agregar una nueva pulsera, visualizar una pulsera ya conectada y abrir las opciones de menú. 

* Al añadir una nueva pulserá, navegaríamos hasta la Ilustración 10 donde al comenzar la detección nos
irá apareciendo los dispositivos detectados.


* Al abrir el menú, podremos observar tres opciones; Ajustes, Sobre ti y Salir. En ajustes tendríamos un
acceso directo a las Notificaciones de la aplicación y en Sobre ti tendríamos información relativa al
usuario que está utilizando la pulsera.


* Por último, al clicar sobre el dispositivo conectado en la pantalla principal navegaríamos hacia la
pantalla que observamos en la Ilustración XX. Tendriamos dos opciones:

     1.- Mediciones: opción para visualizar nuestros datos actuales en la aplicación.

     2.- Entrenamiento: opción para monitorizar nuestro entrenamiento durante un tiempo.

</p></div>

<p align="center"><a href="https://imgur.com/97rMWCe"><img src="https://i.imgur.com/97rMWCe.jpg" title="source: imgur.com" /></a></p>


<p align="center"><a href="https://imgur.com/NNh4zlk"><img src="https://i.imgur.com/NNh4zlk.jpg" title="source: imgur.com" /></a></p>

####  1.6.2 PROTOTIPOS DE LA APLICACIÓN WEB

<div class="text-justify"><p>A continuación, se muestra el prototipo de la aplicación web.</p></div>

<p align="center"><a href="https://imgur.com/86LMHLc"><img src="https://i.imgur.com/86LMHLc.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p>Siempre que tengamos acceso a Internet desde el dispositivo donde se acceda a la aplicación web, la pantalla mostrada permite la visualización de la pagina principal cuando accedamos a la web. Según el prototipo, en la pantalla inicial se encontrara alojada una breve descripción del Proyecto .  donde a
través del icono podremos navegar hacia las siguientes opciones.

Si pulsamos sobre el icono Base de Datos se mostrara los datos almacenados. Donde encontrares tres botones con diferentes opciones para el usuario. Ademas encontraremos un opción de buscar para una mejor navegación hacia los datos</p></div>

<p align="center"><a href="https://imgur.com/eyDl5dr"><img src="https://i.imgur.com/eyDl5dr.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p>Si, por el contrario, pulsamos en el icono modelo del campo Entrenamiento la aplicación mostrara información sobre el modelo de clasificación </p></div>

<p align="center"><a href="https://imgur.com/pcBQv0F"><img src="https://i.imgur.com/pcBQv0F.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p>Si, pulsamos en el icono Análisis Personalizado modelo del campo Entrenamiento la aplicación se desplegara tres opciones de los pacientes en la cual podremos visualizar su rutina personalizada de cada uno de ellos.</p></div>

<p align="center"><a href="https://imgur.com/3XJB6Tz"><img src="https://i.imgur.com/3XJB6Tz.jpg" title="source: imgur.com" /></a></p>

<p align="center"><a href="https://imgur.com/LRDh0tg"><img src="https://i.imgur.com/LRDh0tg.jpg" title="source: imgur.com" /></a></p>

<p align="center"><a href="https://imgur.com/Aw20rpx"><img src="https://i.imgur.com/Aw20rpx.jpg" title="source: imgur.com" /></a></p>





