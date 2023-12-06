# Registro de labores hechas y problemas encontrados

## 18/9/23

Se hizo entrega de un sensor digital DHT11 y una placa ESP32.

Realizamos una corrección del plan de proyecto en conjunto con Fernando del cual se deben realizar las siguientes correcciones/mejoras:

1. Introducción:
    > * "Telgopor" no hacer tanto énfasis en el material aislante térmico, sino entenderlo como un __**Lugar Aislado**__
    > * Si bien una de las ideas principales es el __**Monitoreo**__, también debemos hacer foco en el __**Control**__
    > * Eliminar de la introducción las referencias al Telgopor y al sensor DHT11.

2. Objetivos:
    > * No es tanto la __**Medición**__ el enfoque principal sino el __**Control**__
    > * Agregar que se realiza un "Calentador" mediante resistencia/s cerámica/s

3. Esquema Gráfico:
    > * Se utilizara un ESP32 para el procesamiento paralelo y la comunicación. (Se planteó un WeMos pero se descarto)

4. Software:
    > * Interfaz de Usuario HTTP, como primera medida

5. ESP/uControlador:
    > * Debe tener control y Acceso/Interfaz (HTTP; Wifi Access Point)

## 21/9/23

En el día de la fecha tuvimos una reunión de manera de definir las tareas próximas a realizar. Llegamos a la conclusión que debemos investigar sobre los siguientes temas:

1. Conectar la placa ESP32 a Wifi.
2. Montar un servidor HTTP en el ESP32, que muestre una interfaz para:
    > * Configurar el dispositivo
    > * Leer los datos del bróker MQTT
3. Programar los sensores (DHT11 e Infrarrojo)
4. Enviar los datos a un servidor (por MQTT)

Aunque primordialmente debemos ver la manera de montar el servidor web dentro del ESP32, de manera que el trabajo recolectado por los sensores y la comunicación sea eficiente.

***

Tuvimos las siguientes dudas/complicaciones

Definir que sensor infrarrojo y cuales/cuantas resistencias cerámicas utilizaremos. [COMPLETADO]
El segundo sensor DHT11 será digital como el primero que obtuvimos o será analógico. [COMPLETADO]

## 11/10/23

En resumen iniciamos el repositorio para el proyecto, de manera de probar el estado de los sensores y comenzar a montar el servidor web HTTP.
Utilizamos la plataforma de desarrollo PlatformIo dentro de la herramienta Visual Studio Code para la programación del microcontrolador. Además conectamos el hardware y testeamos los sensores para el proyecto.

Realizamos los cálculos para obtener la tensión suministrada a las resistencias de la siguiente manera:
![calculos resistencias](https://github.com/JandroMejia97/heat-isolation-esp32/assets/111906750/071f7b59-1282-4565-8adb-cba9f546282c)

* Conectamos las resistencias con la fuente de alimentación y verificamos su correcto funcionamiento. Observamos que si le suministramos 5V de alimentación las resistencias tardan bastante en calentar el ambiente. El valor de tensión practico optimo es de 12V, pero el cable de cobre que esta soldado al dispositivo no soporta dicha tensión.

* Investigamos mediante el datasheet de los sensores el correcto montaje de los sensores con el ESP32 utilizando una placa de pruebas (protoboard).
* Conexión del sensor infrarrojo
    ![Protoboard Inf](https://github.com/JandroMejia97/heat-isolation-esp32/assets/111906750/0476fe0f-6146-4bd1-a4dc-90cd60e75e61)
* Además podemos observar el censado correspondiente de los datos en la terminal serie:
    ![CensadoDatos Inf](https://github.com/JandroMejia97/heat-isolation-esp32/assets/111906750/546b547d-0865-4d8b-8da2-9685a8d11e05)
* Conexión del sensor DHT11
    ![Protoboard DHT11](https://github.com/JandroMejia97/heat-isolation-esp32/assets/111906750/17dc24b3-782b-467b-8ddb-c64539c11854)
* Siguiendo el mismo enfoque mostramos el censado de datos del sensor de temperatura y humedad relativa:
    ![Censado de datos DHT11](https://github.com/JandroMejia97/heat-isolation-esp32/assets/111906750/53dbbdb6-60a4-4217-bf07-cab1537a8472)

Dudas/requisitos que tenemos:

* Como hacer la lógica de conexión/desconexión para la resistencia en la interfaz web.
* Necesitamos cable de cobre que soporte 12V (el cable soldado a las resistencias cerámicas no soporta los volts necesarios para que las resistencias calienten de forma optima). Una alternativa seria conectarlo a 5V pero se tarda mas en ver un cambio en la temperatura.

## 23/10/23

Se implemento una primer versión de un servidor HTTP en modo STA, con un par de botones de prueba. Para esto se utiliza la librería Wifi.h
Cuando nos conectamos mediante la dirección IP que proporciona el ESP, podemos observar la siguiente vista:

![image](https://github.com/JandroMejia97/heat-isolation-esp32/assets/111906750/c5c228cd-95f1-41ca-b070-a0eb4e1d8856)

> Una posible mejora es utilizar el ESP para generar su propia red WiFi en modo AP para que se conecten el resto de los dispositivos

## 30/10/23

* Se comenzó a realizar un primer prototipo para el ambiente controlado. Se disponen de manera adecuada los sensores para que midan correctamente los datos.
* Se conectó un relé para controlar la fuente de alimentación mediante un pin del ESP de la siguiente manera:

![image](https://github.com/JandroMejia97/heat-isolation-esp32/assets/111906750/e8eb0fe3-56e8-423d-800e-eba8aa25deea)

* Se hicieron las pruebas necesarias para comprobar su correcto funcionamiento.
* Se implementaron diagramas de estados que simulan el funcionamiento de los servidores HTTP y MQTT:

![image](https://github.com/JandroMejia97/heat-isolation-esp32/assets/111906750/a5ebccb1-225c-43be-8481-5d0b3d01d816)

## 31/10/23

Conseguido el acceso para edición (Prof. Fernando), recuerdo lo más importante que envié por correo para que quede documentado en esta bitácora:

* El software del proyecto debe ser presentado como un proyecto del IDE de Arduino, listo para ser utilizado a partir de lo que se obtiene en este repositorio
* Es importante que la documentación permita replicar rápidamente el proyecto sin tener que recurrir a otras fuentes de información
* El sistema debe levantar su propia red WiFi, no depender de un Access Point externo

Respecto a "Como hacer la lógica de conexión/desconexión para la resistencia en la interfaz web":

* Pueden tener un botón "toggle" o dos botones "On" y "Off" para que el usuario controle de manera directa la alimentación de las resistencias
* El sistema debe tener un límite configurado para la temperatura máxima. El control de temperatura máxima debe tener prioridad sobre lo que el usuario requiera. Ej: si se configura temperatura máxima de 45C, las resistencias no deberían tener alimentación aunque el usuario requiera "On".
* Aunque es interesante "prender" y "apagar" a requerimiento del usuario, lo importante del proyecto es la experimentación de la variación térmica del sistema respecto de la transferencia de calor hacia el exterior, tal como lo comenté en persona. Les sugiero que en el Informe de Avance ya planteen (no necesariamente implementen todavía) los experimentos a realizar para directamente dedicarse a esos experimentos sobre el final del desarrollo una vez evaluado el Informe. Si no se les ocurre nada al respecto, me avisan por correo y lo conversamos en la clase previa a la entrega del Informe de Avance para que queden planteados

Dado que ya tienen algunas partes probadas, les sugiero avanzar con un primer prototipo construido para ser incluido en el Informe de Avance y no postponer mucho la construcción. Si necesitan materiales, me avisan.

Se recomienda poner en esta bitácora lo que van decidiendo y acordando con el prof. para mantener un seguimiento del avance. Ahora mismo no es necesario que pongan lo que hemos conversado en clase entre el 11/10 y el 31/10, pero a partir de ahora les sugiero mantener el hilo conductor del avance en esta bitácora para la trazabilidad de las decisiones, implementaciones, verificaciones, experimentos, etc.

## 01/11/23

Se procede a implementar FreeRTOS para optimizar la planificación de las tareas que realizará el sistema y que han sido identificadas hasta el momento.

* __T1__: Lectura del DHT11 interno.
* __T2__: Lectura del sensor infrarrojo.
* __T3__: Lectura del DHT11 externo.
* __T4__: Envío de datos al servidor.
* __T5__: Comparación de las temperaturas: Temp. Internas vs Temp. Deseada, Temp. Deseada vs Temp. Máxima.
* __T6__: Servidor HTTP para gestión manual.
* __T7__: Verificación del estado de la red.

Hasta el momento, se han implementado las tareas 1, hasta la 5 y 7. La tarea 6 sigue en desarrollo.

Se comenzó el desarrollo del primer prototipo de ambiente controlado.

## 05/11/23

Se procedió probar de manera integral las tareas implementadas usando FreeRTOS, pero no se obtuvieron resultados satisfactorios. A continuación, se muestra una imagen con los errores obtenidos al ejecutar dichas tareas:

![Errores obtenidos al ejecutar tareas](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/05710cb6-26c1-421f-bbcb-b76415d450b6)

## 06/11/23

Después de varios intentos fallidos para hacer funcionar la configuración de las tareas con FreeRTOS, desistimos de este enfoque e intentamos realizar la ejecución de las tareas mediante interrupciones. Dichas tareas se ejecutarían de la siguiente manera:

* __T1__ - Cada 15 segundos
* __T2__ - Cada 15 segundos
* __T3__ - Cada 15 segundos
* __T4__ - Cada 10 segundos
* __T5__ - Cada 15 segundos
* __T6__ - No aplica
* **T7* - Cada 20 segundos

De lo anterior, podemos determinar que el MCM de todas las tareas es de 5 segundos, por lo cual, tenemos que configurar el temporizador para que produzca una interrupción en dicho intervalo de tiempo. Para ello, nos basamos en la información disponible en los siguientes enlaces:

* [ESP32 Timers & Timer Interrupts](https://circuitdigest.com/microcontroller-projects/esp32-timers-and-timer-interrupts)
* [ESP32 Timers & Timer Interrupt Tutorial (Arduino IDE)](https://deepbluembedded.com/esp32-timers-timer-interrupt-tutorial-arduino-ide/)

Por lo tanto, para determinar el número *ticks* necesarios, tenemos que usar la siguiente ecuación:
$$T_{out}=TimerTicks*\frac{Prescaler}{TimerClockSpeed}$$

Donde:

* $T_{out}$: Tiempo deseado en *s*. En nuestro caso, 5 segundos.
* $Prescaler$: Valor del prescaler. Para el ESP32, este valor es de 80.
* $TimerClockSpeed$: Frecuencia del reloj del timer en *Hz*. Para el ESP32, esta frecuencia es de 160 MHz.

Por lo tanto, el número de ticks necesarios para el temporizador está dado por:
$$TimerTicks=\frac{T_{out}*TimerClockSpeed}{Prescaler}$$

Así, el número de ticks necesarios para el temporizador es de:
$$TimerTicks=\frac{5s*160000000Hz}{80}=10,000,000$$

Por lo tanto, el código para configurar el temporizador es el siguiente:

```c++
// Configuración del temporizador
hw_timer_t * timer = NULL;
portMUX_TYPE timerMux = portMUX_INITIALIZER_UNLOCKED;
const int timerTicks = 10000000;

void IRAM_ATTR onTimer() {
  portENTER_CRITICAL_ISR(&timerMux);
  // Tareas a ejecutar
  portEXIT_CRITICAL_ISR(&timerMux);
}

void setup() {
  // Inicialización del temporizador
  timer = timerBegin(0, 80, true);
  timerAttachInterrupt(timer, &onTimer, true);
  timerAlarmWrite(timer, timerTicks, true);
  timerAlarmEnable(timer);
}

void loop() {
  // Nada que hacer
}
```

Con esto, se procedió a verificar el funcionamiento de las tareas.

## 07/11/23 - Ensamblado

En la fase de ensamblado, se adquirió una placa perforada de dimensiones 5x10 junto con dos tiras de 40 pines. En este proceso, todos los componentes, incluyendo los sensores DHT, el relé y el sensor infrarrojo, fueron soldados a la placa perforada.

![Imagen de WhatsApp 2023-11-09 a las 23 46 36_42abf74b](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/8300334e-013b-4d35-b292-3cb625042bdd)

![Imagen de WhatsApp 2023-11-09 a las 23 46 36_12248cae](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/5855ff12-c83f-406d-9034-1a40c61a4712)

Esta meticulosa labor de soldadura garantizó una conexión robusta y eficiente de los componentes a la placa, facilitando la interacción y el intercambio de datos entre ellos. Este enfoque de ensamblado proporciona una base sólida para el funcionamiento coherente del sistema, asegurando la integridad de las conexiones eléctricas y la estabilidad del prototipo del ambiente controlado.

![Imagen de WhatsApp 2023-11-09 a las 23 46 36_febb77e4](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/cf0497e4-ed17-4dda-b388-82383dcc7b71)

![Imagen de WhatsApp 2023-11-09 a las 23 46 34_7e5d7f7f](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/3d4eb06f-6c01-433f-aab5-5ced35071134)

## 07/11/2023 - Programación

Continuando con las pruebas en la temporización de las tareas nos percatamos de que, aunque la temporización estaba funcionando correctamente y el ESP32 intentaba leer datos de la cola para enviarlos al servidor, este se reiniciaba cada vez que se ejecutaban las tareas 1, 2 y 3, correspondientes a la lectura de los sensores, tal como se muestra en la siguiente imagen:

![image](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/592e74e4-cdb8-4ec0-af13-490bead6106e)

## 13/11/2023 - Uso de la Bitácora (prof. Fernando)

La bitácora debe ser utilizada como tal, es decir como bitácora:

* Escrituras secuenciales, una entrada no debería ser anterior en el tiempo a otra ya realizada.
* Lectura secuencial, una entrada se refiere a otra anterior (ej: resuelve o responde a un problema/pregunta de una entrada anterior) o es nueva (suelen ser la mayoría).

## 13/11/2023 - Evaluación, Consultas y Explicaciones sobre el Inf. de Avance (prof. Fernando)

Incluir el gráfico que se hizo en la pizarra. Es conveniente que identifiquen/expliquen brevemente lo que fue detallado en cada caso.

Incluyan la lista de materiales que necesitan para que les sea entregado y esperen confirmación por plataforma de comunicación con la cátedra para recibirlo.

Incluyan el material adquirido y el costo cubierto por la cátedra

Recuerden entregar todo el material utilizado además del que quede como parte integrante del proyecto (ej: un ESP32 "extra" que se les entregue para el desarrollo distribuido).

## 15/11/2023 - Notas prof. Fernando

Agregar foto del material entregado hoy

En el informe final pongan explícitamente la url de este repositorio y aclaren que en el repositorio está la bitácora con formato de wiki

## 16/11/2023 - Notas prof. Fernando

Habiendo revisado el repositorio, no está el proyecto para el IDE de Arduino que corresponde a lo que entregaron como informe de avance. Para la entrega final:

* El código en producción es el que corresponde al proyecto del IDE Arduino. Como les fue comentado, pueden desarrollar en el IDE que uds. elijan, pero la entrega debe funcionar a partir del proyecto del IDE de Arduino.
* De manera similar al comentario anterior, toda consulta y evaluación será hecha sobre el proyecto del IDE de Arduino.
* Deben explicitar la configuración del proyecto del IDE de Arduino con el cual compilan y suben el código, en particular la placa configurada en el IDE y si es necesario cambiar los valores "default" para esa placa seleccionada en el IDE.

Como para adelantar trabajo, ya pueden empezar a subir en el repositorio el código que vayan transportando al IDE para poder evaluarlo y probar que efectivamente el proyecto es replicable en el IDE que corresponde.

> [Enlace al proyecto Arduino IDE](https://github.com/JandroMejia97/heat-isolation-esp32/tree/feature/arduino/lib)

## 18/11/2023 - Maquina de estados

Luego del feedback recibido el lunes 13 y las sugerencias del profesor, procedimos a plantear la siguiente máquina de estados:

![Máquina de estados](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/3194cc24-e0e3-455e-aa3b-df891a4a7a3a)

En la imagen anterior se pueden observar los diferentes estados que tendrá el dispositivo, así como las variables de control que serán usadas para determinar si se debe permanecer en un estado en particular o cambiar a otro.

Cabe mencionar que el valor de frontera de algunas de estas variables ha sido definido de manera arbitraria. Como ejemplo podemos mencionar que consideramos que 10% es el error máximo aceptable entre las mediciones a comparar, como lo son, la __temperatura interna__ vs la __temperatura deseada__ que el usuario configura para el experimento, así mismo para la comparación entre la __temperatura interna__ y la del __exterior__ al momento de medir la transferencia de calor.

Luego, procedimos a programar el código correspondiente dicha máquina de estados, durante dicho proceso, volvimos a intentar generar interrupciones para realizar las mediciones cada cierto tiempo, pero obtuvimos el mismo resultado anterior. Sin embargo, en esta ocasión logramos identificar que el problema es generado al imprimir datos en la terminal, lo que provoca que el watchdog interrumpa el proceso y reinicie el dispositivo.

Por ahora, decidimos dejar de usar interrupciones y realizar una espera bloqueante mínima de $10\mu s$, para reducir la pérdida de eventos provenientes del servidor HTTP. Queda por determinar si dicho valor es suficiente o se puede incrementar.

## 18/11/2023 - Front End

Implementación de tres vistas HTML: index.html, on.html, e informe.html.

* __index.html:__ Interfaz principal para monitorear y controlar el sistema.

    ![index.html: Interfaz principal para monitorear y controlar el sistema.](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/aba396a3-cf6a-4e65-9970-e7e3a5b65b3d)

* __on.html:__ Vista para monitorear,apagar o finalizar el censado de datos del sistema de calefacción.

    ![on.html: Vista para monitorear,apagar o finalizar el censado de datos del sistema de calefacción.](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/12af5227-4cdf-47eb-8bdc-558c488eb59c)

* __informe.html:__ Presentación de informe y registro de datos de temperatura.

    ![informe.html: Presentación de informe y registro de datos de temperatura.](https://github.com/JandroMejia97/heat-isolation-esp32/assets/32623757/68c4ace5-f09f-4537-84e0-2bf83f8ff87c)

* Pruebas exitosas de las vistas en un entorno local.

Este resumen destaca la implementación exitosa de las tres vistas HTML y las funcionalidades asociadas para monitorear, controlar y visualizar datos del sistema. Se ha logrado una interfaz funcional y atractiva para el usuario.

## 20/11/2023 - Notas prof. Fernando

Por favor utilicen la bitácora con la sintaxis que uds. mismos definieron (la referencia al "link al proyecto Arduino IDE" no es consistente).

Tengan en cuenta que están sobre las semanas finales del proyecto y las dudas que surjan no necesariamente serán respondidas de manera "inmediata". Dado que esta semana y la que viene no hay clase del lunes, se sugiere coordinar una clase de consulta en la semana para resolver dudas y evaluar avance semanal para la finalización del proyecto. Comunicarse por plataforma de la cátedra.

## 20/11/2023

El día 19/11 por error se pisó el contenido de la bitácora del trabajo realizado el día 18/11, ahí realizamos la actualización correspondiente y puede visualizar los cambios realizados en [este enlace](https://github.com/JandroMejia97/heat-isolation-esp32/wiki/Bit%C3%A1cora/_compare/236429a51fd74c24911a7b2f0fce9e0be1b25f47...3a07fa9179bbde9abd66fe306bda7d928b52a9bf).

## 20/11/2023 - Integración

Se procede a integrar los módulos que manejan los sensores y la máquina de estados, junto al servidor HTTP y las vistas web.

Para ello, se creó un archivo llamado `main.cpp` que contiene el código principal del proyecto. En este archivo, se inicializan los módulos y la máquina de estados.

También, se crea un archivo llamado `credentials.h` que contiene las credenciales del Access Point. Este archivo no se sube al repositorio, ya que contiene información sensible.

Además, en las vistas web se hace uso de Fetch API para obtener datos del servidor y actualizar la interfaz.

## 22/11/2023 - Prof. Fernando

Recuerden que, como fue explicado, este proyecto tiene una forma de utilización muy directa y sencilla, con lo cual la interfaz y sincronizaciones predefinidas también son muy directas y sencillas. Es posible que agregar capas de software como Fetch API genere más problemas que soluciones.

## 22/11/2023 - Avances

> Fetch API lo utilizamos solamente en el navegador, para consumir los endpoints REST que creamos para obtener el estado del dispositivo.

Trabajo realizado:

* Corrección de errores al definir los diferentes endpoints HTTP y su respectivo handler.
* Montar imagen con el sistema de archivos en el microcontrolador para gestionar vistas y archivos estáticos (estilos y JavaScript).
* Integrando todo el sistema junto con el servidor HTTP, mediante la interacción con las vistas.
* Validación de la interacción entre las vistas.

El servidor HTTP cuenta con los siguientes endpoints:

| Método | Endpoint | Descripción |
| ------ | -------- | ----------- |
| GET  | /           | Vista principal |
| POST | /           | Válida los parámetros e inicia el censado de datos |
| GET  | /on         | Vista para visualizar el estado del sistema y finalizar el censado de datos |
| GET  | /status     | Obtiene el estado del sistema |
| GET  | /report     | Vista para visualizar el informe y obtener las mediciones realizadas |
| GET  | /results    | Obtiene las mediciones realizadas |
| GET  | /styles.css | Obtiene el archivo de estilos |
| GET  | /index.js   | Obtiene el archivo de JavaScript |
| GET  | any         | Devuelve un error 404 |

## 24/11/23 - Consideraciones importantes

Tuvimos un feedback con nuestro cliente, Fernando. En este encuentro se hizo hincapié sobre los requerimientos indispensables para la realización del proyecto.

### Temas destacados

A lo largo del desarrollo se tomaron decisiones personales como utilizar un Servidor MQTT y utilizar el kernel FreeRTOS para la planificación de tareas.
Debido a que se perdía el foco esencial del proyecto, se optó por descartar ambas implementaciones (esto no quiere decir que a futuro sean tenidas en cuenta).

Las razones actuales son las siguientes:

* Servidor MQTT:

    Una de las ventajas es poder ver de forma gráfica y ordenada los experimentos de *Transferencia de calor*. Si bien aporta claridad y es agradable a la vista, a fines funcionales no hay mejoras.

    Una de las desventajas es que al utilizarse como suscriptor en un MQTT personalizado, no aporta generalidad.

    Otra desventaja es que estar montado sobre una página web especifica, el ESP debe utilizarse en modo STA. Esto aporta complejidad y excede los requerimientos del usuario.

* FreeRTOS:

    Es un kernel que se utiliza específicamente para planificación de tareas en tiempo real. Cómo se charlo en el día de la fecha, se llego a la conclusión de que las tareas eran completamente secuenciales una respecto de otra.

    El único caso que es independiente de dichas tareas es cuando el usuario desea *apagar* el dispositivo en funcionamiento.

    Cómo conclusión no se logra explotar las capacidades FreeRTOS ante nuestro problema. Se agrega complejidad innecesaria.

### Decisiones destacadas

* Se realiza la configuración del ESP en modo AP, de está forma no necesitamos conexión a internet ya que solo debemos proveer al usuario una IP local.
Para el HTTP se hace uso de las siguientes librerías:
* __SPIFFS__ para el manejo de archivos estáticos. Esto aporta organización frente al manejo de dicho contenido y las distintas extensiones que solicita el usuario
* __ESPAsyncWebServer__ para el manejo de solicitudes /GET y /POST.

### Transferencia de calor

Para el cálculo de transferencia consideramos, en primer lugar, utilizar las fórmulas de transferencia de calor por:

#### Conducción

$$ q = kA(T_{objeto}-T_{ambiente})$$

Donde:

* *k*: Conductividad
* *A*: Área del objeto que transfiere calor

#### Radiación

$$ q= \epsilon\delta A(T_{objeto}-T_{ambiente}) $$

Donde:

* *$\epsilon$*: Emisitividad del objeto
* *$\epsilon$(arcilla 70°)*: *0.9 - 0.95*
* *$\delta$*: Constante de Stefan-Boltzmann
* *A*: Área del objeto

> Para realizar un cálculo exacto hay que tener en cuenta ambas formas de transferencia de calor. Siendo la predominante la transferencia por conducción.
Por diversas cuestiones se decidió descartar esta opción y tomar en cuenta la siguiente formula.

Otro que nos planteamos fue utilizar la diferencia entre temperaturas medidas por el sensor DHT en diferentes lugares del experimento.

Las formulas que se utilizaron son las siguiente:

$$ Error Interno = \left|\frac{(T_{DHTInterno} - T_{Deseada})}{T_{Deseada}}\right| < 0,05 $$

$$ Error Externo = \left|\frac{(T_{DHTInterno} - T_{DHTExterno})}{T_{DHTExterno}}\right| < 0,05 $$

En nuestra implementación se considera que un error menor al 5% es suficiente para obtener el resultado esperado. En caso que se quiera una mayor precisión se debería utilizar un error menor.

## 25/11/23 - Consultas sobre medición de experimentos

A día de hoy nos encontramos en condiciones de realizar los diferentes experimentos para controlar y medir la transferencia de calor. Nos interesaría saber con que profundidad y cuantos experimentos deberíamos llevar a cabo.

## 27/11/23 - Prof. Fernando

Sobre los experimentos, tengan en cuenta:

* Lo indicado en el comentario del 20/11 respecto a acordar una clase de consulta presencial.
* En cada explicación que tuvieron del sistema, tanto a ppios. del curso como en reuniones posteriores, se hicieron esquemas o explicaciones en el pizarrón del que tomaron fotos y pueden utilizar para tener como referencia en lo que se confirme en la consulta presencial. Esas fotos no han sido volcadas en esta bitácora y sería bueno que estén, tanto para referencia como para tener como punto de partida para/en la consulta presencial. Si no las tienen, no se preocupen, aunque deberían estar.

Respecto a lo comentado con fecha del 24/11:

* La reunión no fue ese día. Si bien no es necesariamente relevante, cuando a futuro se lea puede interpretarse que se hizo ese día. Es importante reflejar en la bitácora lo que se hizo cuando se hizo o al menos cuándo se hizo. Puede ser algo del estilo: "el día dd/mm/aa ... etc.". Es decir: se puede dejar constancia en la bitácora algo que sucedió en el pasado, indicando cuándo se llevó a cabo la tarea de la que se deja constancia.
* En este caso, dado que son consideraciones de requerimientos, es importante considerar que son detalles que se determinaron al ppio. del curso y que se ajustaron o repitieron y se dieron detalles específicos en esta reunión.

## 05/12/23 - Refinamiento del prototipo

Continuando con el trabajo realizado el día 22 de noviembre, se procede a refinar un poco más el funcionamiento del prototipo, ya que se detectaron algunos errores en el funcionamiento del mismo.

Se procede a realizar las siguientes correcciones:

* Uso de la librería __AsyncJson__ para el manejo de datos en formato JSON.
* Actualización de IDs en las vistas HTML.
* Implementación de Prettier para el formateo de código.

Luego de realizar las correcciones mencionadas anteriormente, se procede a realizar las siguientes pruebas:

* Conexión al servidor HTTP.
* Configuración de los parámetros del sistema.
* Inicio del censado de datos.
* Finalización del censado de datos.
* Visualización de los datos obtenidos.

Las pruebas mencionadas anteriormente fueron realizadas con éxito.
