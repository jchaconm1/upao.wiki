## APLICACIÓN ANDROID

<div class="text-justify"><p>Podremos encontrar los conceptos estudiados para poder desarrollar correctamente la aplicación Android. Además, visualizaremos las distintas pantallas de la aplicación y como navegar entre ellas, así como distintas partes de código que son claves para el correcto funcionamiento de la aplicación.</p></div>

#### 1.1 ANDROID

<div class="text-justify"><p>Android es un sistema operativo basado en el núcleo Linux. Fue diseñado principalmente para dispositivos móviles con pantalla táctil, como teléfonos inteligentes, tablets y también para relojes inteligentes, televisores y automóviles</p></div>

<div class="text-justify"><p>El éxito del sistema operativo se ha convertido en objeto de litigios sobre patentes en el marco de las llamadas «Guerras por patentes de teléfonos inteligentes» entre las empresas de tecnología.


Algunas características destacables de este sistema operativo son las siguientes: </p></div>

*  La plataforma es adaptable a pantallas de mayor resolución, VGA, biblioteca de gráficos 2D, biblioteca de gráficos 3D basada en las especificaciones de la OpenGL ES 2.0 y diseño de teléfonos tradicionales.


* Hace uso de SQLite, una base de datos liviana, que es usada para propósitos de almacenamiento de datos.


* Android soporta las siguientes tecnologías de conectividad: GSM/EDGE, IDEN, CDMA, EVDO, UMTS, Bluetooth, Wi-Fi, LTE, HSDPA, HSPA+, NFC y WiMAX, GPRS, UMTS y HSDPA+.


#### 1.2 BLUETOOTH LOW ENERGY 

<div class="text-justify"><p>Bluetooth de baja energía (Bluetooth Low Energy, BLE) es una nueva tecnología digital de radio interoperable para pequeños dispositivos desarrollada por Bluetooth.


Este tipo de tecnología permite la comunicación entre dispositivos de pila de botón y dispositivos Bluetooth
que opera en 2.4 GHz, con una tasa de transferencia de 1 Mbps en la capa física. Está basado en un microchip de bajo costo con opciones más amplias para su empleo en la industria. Tiene soporte para seguridad, ya que emplea el sistema de cifrados AES y esquemas de seguridad Configurables.


El nuevo sistema bluetooth 4.0 viene incorporado en los smartphones a partir del 2013. Con esta tecnología
Bluetooth ha mejorado el radio de transferencia (hasta 100 metros) y la velocidad de transferencia.


Bluetooth LE también es la pieza clave del Internet de las Cosas, objetos cotidianos como los electrodomésticos, conectados permanentemente a Internet o directamente entre si, porque esta nueva tecnología consume tan poco que no tenemos que recargar el emisor o receptor de Bluetooth LE en muchos meses.</p></div>


#### 1.2.1 INTEGRACIÓN BLE-ANDROID

<div class="text-justify"><p>Android 4.3 (API 18) introduce soporte para Bluetooth Low Energy y proporciona funciones que las aplicaciones podrán utilizar para descubrir dispositivos BLE, consultar atributos de estos dispositivos y transmitir información.


A continuación, se describen los principales términos y conceptos de BLE:</p></div>

* Generic Attribute Profile (GATT). El perfil GATT es una especificación general para enviar y recibir fragmentos cortos de datos conocidos como “atributos” sobre un enlace BLE (entre un servidor y un cliente). Un perfil es una especificación de cómo funciona un dispositivo en una aplicación particular.


* Attribute Protocol (ATT). ATT está optimizado para funcionar en dispositivos BLE. Cada atributo se identifica de forma única por un identificador universalmente único (UUID), que es un formato
estandarizado de 120 bits para un ID de cadena utilizado para identificar de forma exclusiva la información. Los atributos transportados por ATT son formateados como características y servicios.


* Characteristic. Una característica contiene un valor único y n descriptores que describen el valor de
la característica.


* Descriptor. Los descriptores son atributos definidos que describen un valor característico.


* Service. Un servicio es una colección de características. Un perfil es una colección de uno o múltiples servicios. Cada servicio puede contener una o múltiples características.


<p align="center"><a href="https://imgur.com/cSXjH00"><img src="https://i.imgur.com/cSXjH00.jpg" title="source: imgur.com" /></a></p>


#### 1.3 DESARROLLO DE LA APLICACIÓN ANDROID

<div class="text-justify"><p>Luego de definir de la forma más completa posible tanto el comportamiento de la aplicación como sus objetivos y requisitos, en este apartado encontraremos el traslado de toda esa información a código.</p></div>

#### 1.3.1 PERMISOS

<div class="text-justify"><p>Para empezar con el desarrollo de la aplicación será necesario establecer los permisos necesarios en el fichero AndroidManifest.xml.</p></div>

```android
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" /> 
```

<div class="text-justify"><p>Además, a partir de una determinada API de Android, no sería necesario solo con establecer los permisos, sino que es obligatorio hacer saber al usuario que la aplicación está requiriendo esos permisos. Por tanto, tendremos que incluir el siguiente código.</p></div>

```android
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) 
  {
    checkAndRequestPermissions();
  }

@TargetApi(Build.VERSION_CODES.M)
private void checkAndRequestPermissions() 
  {
    List<String> wantedPermissions = new ArrayList<>();

    if (ContextCompat.checkSelfPermission(this,
Manifest.permission.BLUETOOTH) == PackageManager.PERMISSION_DENIED)
 wantedPermissions.add(Manifest.permission.BLUETOOTH);
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.BLUETOOTH_ADMIN) == PackageManager.PERMISSION_DENIED)
 wantedPermissions.add(Manifest.permission.BLUETOOTH_ADMIN);
    if (ContextCompat.checkSelfPermission(this, 

    if (!wantedPermissions.isEmpty())
        ActivityCompat.requestPermissions(this, 
        wantedPermissions.toArray(new
String[wantedPermissions.size()]), 0);

```

#### 1.3.2 CONEXIÓN SMARTBAND XIOMI MIBAND2

<div class="text-justify"><p>El desafío más importante al que nos sometíamos con la realización del proyecto es la conexión entre la smartband y el smartphone y la lectura correcta de los datos de los sensores en tiempo real</p></div>

#### 1.3.2.1 DETECTAR SMARTBAND

<div class="text-justify"><p>La primera tarea que se debe realizar para iniciar una comunicación entre dispositivos BLE consiste en ejecutar un análisis (scan) para recuperar la referencia del dispositivo BLE Correspondiente. Esta operación está asegurada por el objeto BluetoothAdapter, sin embargo, el procedimiento difiere en función de si la aplicación está destinada a un terminal que ejecuta la versión 21 de Android (Android Lollipop) o inferior (a partir de la versión de API 18, Jelly Bean).


Para las versiones de Android inferiores a Android 21, es directamente la instancia de BluetoothAdapter la que
lanza el scan, invocando el método startLeScan(). Este método devolverá un valor booleano que indica si el
scan se ha realizado con éxito o no. El parámetro de tipo BluetoothAdapter.LeScanCallback es una interfaz en
la que la instancia proporcionada se invocará como retorno, cuando se haya detectado algún objeto BLE desde
el adaptador. Para detener el análisis, invocaremos al método stopLeScan().


A partir de la API 21, la búsqueda de objetos BLE se realiza mediante una instancia de la clase BluetoothLeScanner. Esta clase expone varias versiones del método startScan(), método que inicia la búsqueda
de objetos BLE. El parámetro callback que incluimos dentro de la llamada al método startScan() es una instancia de ScanCallback, clase abstracta cuyo método onScanResult se invocará cuando se detecte algún objeto BLE.</p></div>

```android
public void startScan(List<ScanFilter> filters, ScanSettings settings,
 final ScanCallback callback) {
 startScan(filters, settings, null, callback, null);
}

```

<div class="text-justify"><p>Como podemos observar el método startScan() también permite especificar ciertos filtros para los objetos BLE detectados, así como parámetros suplementarios para la búsqueda.


El objeto de tipo ScanResult incluirá el conjunto de información relativa al resultado de la búsqueda. Entre los métodos que presenta se incluyen getDevice() y getRssi().</p></div>


```android
private ScanCallback getScanCallback() {
   if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
    newLeScanCallback = new ScanCallback() {
       @TargetApi(Build.VERSION_CODES.LOLLIPOP)
       @Override
       public void onScanResult(int callbackType, ScanResult result) {
         super.onScanResult(callbackType, result);
         try {
              ScanRecord scanRecord = result.getScanRecord();
              ParcelUuid[] uuids = null;
              if (scanRecord != null) {
              //logMessageContent(scanRecord.getBytes());
List<ParcelUuid> serviceUuids = scanRecord.getServiceUuids();
              if (serviceUuids != null) {
 uuids = serviceUuids.toArray(new ParcelUuid[0]);
               }
          }
          LOG.warn(result.getDevice().getName() + ": " +
                  ((scanRecord != null) ?
scanRecord.getBytes().length : -1));
 handleDeviceFound(result.getDevice(), (short)
result.getRssi(), uuids);
        } catch (NullPointerException e) {
             LOG.warn("Error handling scan result", e);
        }
      }
    };
  }
  return newLeScanCallback;
}
```

#### 1.3.2.2 EMPAREJAR SMARTBAND

<div class="text-justify"><p>Para emparejar (bond) la smartBand deseada con el smartphone sólo tendremos que hacer uso de la instancia BluetoothDevice invocando el método createBond() el cual retornará un booleano que indica si el bond se ha realizado con éxito o no.</p></div>


```android
@RequiresPermission(Manifest.permission.BLUETOOTH_ADMIN)
public boolean createBond() {
     if (sService == null) {
     Log.e(TAG, "BT not enabled. Cannot create bond to 
     Remote Device");
     return false;
   }
   try {
       Log.i(TAG, "createBond() for device " + getAddress() +
            " called by pid: " + Process.myPid() +
            " tid: " + Process.myTid());
        return sService.createBond(this, TRANSPORT_AUTO);
     } catch (RemoteException e) {Log.e(TAG, "", e);}
     return false;
```

#### 1.3.2.3 INTERCAMBIO DE INFORMACIÓN/INTERACCIONES

<div class="text-justify"><p>Las interacciones entre un objeto BLE y un terminal Android se materializan mediante operaciones de lectura y escritura. Estas operaciones se basan ambas en el mismo esquema: la lectura (o escritura) se realiza mediante la instancia de BluetoothGatt, que representa el objeto BLE y el resultado se gestionará con una llamada de retorno mediante la instancia de BluetoothGattCallback.


Los datos expuestos por el objeto BLE, como se explicó anteriormente, se denominan Characteristic. Cada
característica se identifica mediante un identificador único universal (UUID) atribuido por el consorcio
responsable de la norma BLE.


Las características se agrupan por servicio, un servicio puede contener una o varias características. Cada servicio se identifica a su vez con un UUID. Para acceder a una característica, previamente hay que obtener una referencia sobre el servicio correspondiente.</p></div>

#### 1.3.2.3.1 DESCUBRIR LOS SERVICIOS

<div class="text-justify"><p>Para poder acceder a un servicio, es necesario comprobar su disponibilidad sobre el objeto BLE. Para ello, la clase BluetoothGatt provee el método discoverServices(), cuya función es “descubrir” todos los servicios disponibles en el objeto BLE conectado.


Cuando se descubren los servicios, la lista de servicios disponibles está accesible mediante el método
getServices() de la clase BluetoothGatt.


Para conocer el identificador único de un servicio concreto, hay que hacer referencia a la tabla provista por el consorcio encargado de la norma Bluetooth y seguir esta regla:</p></div>

*  El identificador único es una combinación del número de serie asignado por el consorcio (en 4 bytes) y el identificador básico (fijado por la norma) 0000xxxx-1000-8000-00805f9b34fb; las xxxx se reemplazan por el número de servicio.

<div class="text-justify"><p>Para leer una característica la clase BluetoothGatt expone el método readCharacteristic().


En nuestro caso, hemos usado una instancia de MiBand2Service con todos los servicios de la smartband MiBand 2 definidos. A continuación, tenemos varios ejemplos:</p></div>

```android
public static final UUID UUID_SERVICE_MIBAND_SERVICE =
UUID.fromString(String.format(BASE_UUID, "FEE0"));

public static final UUID UUID_SERVICE_MIBAND2_SERVICE =
UUID.fromString(String.format(BASE_UUID, "FEE1"));

public static final UUID UUID_SERVICE_HEART_RATE =
UUID.fromString(String.format(BASE_UUID, "180D"));

public static final UUID UUID_SERVICE_FIRMWARE_SERVICE =
UUID.fromString("00001530-0000-3512-2118-0009af100700");

public static final UUID UUID_CHARACTERISTIC_FIRMWARE =
UUID.fromString("00001531-0000-3512-2118-0009af100700");

public static final UUID UID_CHARACTERISTIC_FIRMWARE_DATA = 
UUID.fromString("00001532-0000-3512-2118-0009af100700");

public static final UUID UUID_CHARACTERISTIC_5_ACTIVITY_DATA = 
UUID.fromString("00000005-0000-3512-2118-0009af100700");

public static final UUID UUID_CHARACTERISTIC_6_BATTERY_INFO =
UUID.fromString("00000006-0000-3512-2118-0009af100700");

public static final UUID UUID_CHARACTERISTIC_7_REALTIME_STEPS =
UUID.fromString("00000007-0000-3512-2118-0009af100700")

public static final UUID UUID_CHARACTERISTIC_AUTH =
UUID.fromString("00000009-0000-3512-2118-0009af100700");

public static final UUID UUID_CHARACTERISTIC_10_BUTTON =
UUID.fromString("00000010-0000-3512-2118-0009af100700");

```

<div class="text-justify"><p>Para leer los datos de estas características sólo sería necesario realizar la Siguiente llamada:</p></div>

```android
BluetoothGattCharacteristic characteristic =
getCharacteristic(MiBand2Service.UUID_CHARACTERISTIC_3_CONFIGURATION);

Characteristic.getValue();

```

#### 1.4 DISEÑO DE LA APLICACIÓN

<div class="text-justify"><p>Se muesta en la pantalla principal de la aplicación un formulario para crear un usuario desarrollada para el proyecto. En ella podemos observar un cuadro para ingresar datos personales y un button cuya función sería registar al siguiente usuario. </p></div>

<p align="center"><a href="https://imgur.com/eyYJgmb"><img src="https://i.imgur.com/eyYJgmb.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p>En La pantalla principal de la aplicación Mi Banda 2 desarrollada para el proyecto. En ella podemos observar un floating action button cuya función sería dirigirnos al siguiente activity para proceder a la detección de la pulsera. Además, contamos con un Navigation Drawer que se mostrará si pulsamos en las tres
líneas que aparecen en la esquina superior izquierda.</p></div>

<p align="center"><a href="https://imgur.com/7FSODwI"><img src="https://i.imgur.com/7FSODwI.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p>Esta función cuenta con tres opciones que podemos visualizar a continuación. Por un lado, en los Ajustes se nos mostrará un acceso directo a las notificaciones generales de la aplicación, mientras que en la opción Sobre ti contaremos con un cuestionario simple de datos del usuario que está haciendo uso de la smartband que son necesarios para el correcto uso de la aplicación. La gestión de estos datos se ha realizado mediante el uso de las Preferences de Android.</p></div>

<p align="center"><a href="https://imgur.com/1M6uMWB"><img src="https://i.imgur.com/1M6uMWB.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p>Siguiendo con el proceso lógico de la aplicación, el siguiente paso sería detectar la smartband MiBand 2, activity al que accederemos como se ha explicado anteriormente. En él nos encontraremos un Button y un ProgressBar para indicar que la detección se está ejecutando.


A través de un ListView iremos mostrando los dispositivos que hayan sido detectados en la búsqueda. Con tan solo pulsar en la pulsera que queramos monitorizar, nos dirigiremos a otro activity para emparejar ambos
dispositivos.</p></div>

<p align="center"><<a href="https://imgur.com/LPqTD3U"><img src="https://i.imgur.com/LPqTD3U.jpg" title="source: imgur.com" /></a></p>


<div class="text-justify"><p>Una vez emparejadas la pulsera con el dispositivo Android se nos mostrará una pantalla como se muestra en la imagen. Podemos observar que es la pantalla principal con un ListView donde visualizamos las pulseras conectadas a la Aplicación. En el Adapter que usa este ListView encontramos la dirección MAC (identificador unívoco) como información relativa a la smartband.</p></div>

<p align="center"><a href="https://imgur.com/iVgYJCK"><img src="https://i.imgur.com/iVgYJCK.jpg" title="source: imgur.com" /></a></p>


<div class="text-justify"><p>Al pulsar sobre la pulsera que estemos usando, nos dirigiremos al siguiente activity donde encontraremos dos fragments con las dos funcionalidades principales de la aplicación.


El fragment que visualizamos por defecto es el relativo a las mediciones actuales. Podemos ver los pasos que
hemos dado durante el día y la frecuencia cardíaca actual, actualizando la pantalla a través del botón que
encontramos en la esquina superior derecha.


Los pasos realizados se mostrarán en un Integer simple mientras que la frecuencia cardíaca se visualiza mediante
un ProgressBar circular. Aunque el valor de frecuencia cardíaca en el que consideramos taquicardia es a partir
de 120, el valor máximo de este ProgressBar es 150 ya que es relativamente fácil llegar a 120 en una sesión de
ejercicio.


Cuando actualizamos los datos de la pantalla y esta registra una frecuencia cardíaca de 0, se nos muestra una
advertencia (Toast) que nos recuerda que nos ajustemos bien la pulsera.</p></div>

<p align="center"><a href="https://imgur.com/y4dYNsh"><img src="https://i.imgur.com/y4dYNsh.jpg" title="source: imgur.com" /></a></p>


<div class="text-justify"><p>La segunda funcionalidad de la aplicación es monitorizar nuestras mediciones en una sesión de entrenamiento, es decir, mientras que estamos haciendo ejercicio.

Para monitorizar las mediciones realizaremos un escaneo tanto de pasos como de la frecuencia cardíaca cada 40
segundos para que sea posible realizar unas mediciones correctas. 

<div class="text-justify"><p>Como se observa para cada medición se añadira un nuevo punto a la gráfica que visualizamos en el activity. Para parar el entrenamiento solo tendremos que pulsar sobre el Button y se reiniciarán todos los contadores.</p></div>

<p align="center"><a href="https://imgur.com/UU139BF"><img src="https://i.imgur.com/UU139BF.jpg" title="source: imgur.com" /></a></p>


<div class="text-justify"><p>Por último, cabe citar que si emparejamos la pulsera con el dispositivo Android, esta se quedará guardada hasta que no la borremos manualmente.


En la pantalla principal, se nos mostrará la pulsera tal y como se explicó anteriormente pero el estado será no
conectado. Si pulsamos sobre ella, el sistema pasará a conectarse con la pulsera automáticamente.


Para borrar la pulsera, dejaremos pulsada la pulsera y se nos mostrará un pop-up para confirmar el borrado de la
misma. Podemos comprobar esta opción en las siguientes ilustraciones.</p></div>

<p align="center"><a href="https://imgur.com/liZp0V9"><img src="https://i.imgur.com/liZp0V9.jpg" title="source: imgur.com" /></a></p>


#### 1.5 DIAGRAMAS DE SECUENCIA DE LA APLICACION

<div class="text-justify"><p>Los diagramas de secuencia de la aplicación facilitan la visualización y el entendimiento de las interacciones entre las distintas partes del sistema</p></div>

<p align="center"><a href="https://imgur.com/sMf4DVa"><img src="https://i.imgur.com/sMf4DVa.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p>Diagrama de secuencia Conexión con la pulsera</p></div>

<p align="center"><a href="https://imgur.com/PAOmIkq"><img src="https://i.imgur.com/PAOmIkq.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p>Diagrama de secuencia - Mediciones</p></div>

<p align="center"><a href="https://imgur.com/gZTq8ps"><img src="https://i.imgur.com/gZTq8ps.jpg" title="source: imgur.com" /></a></p>

<div class="text-justify"><p> Diagrama de secuencia – Entrenamiento</p></div>
