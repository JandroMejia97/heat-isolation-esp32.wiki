**Registro de labores hechas y problemas encontrados:**
## 18/9/23
Se hizo entrega de un sensor digital DHT11 y una placa ESP32

Realizamos una correccion del plan de proyecto en conjunto con Fernando del cual se deben realizar las siguientes correcciones/mejoras:

Introduccion:
  * "Telgopor" no hacer tanto enfasis en el material aislante termico, sino entenderlo como un **Lugar Aislado**
* Si bien una de las ideas principales es el **Monitoreo**, tambien debemos hacer foco en el **Control**


## 21/9/23
En el dia de la fecha tuvimos una reunion de manera de definir las tareas proximas a realizar. Llegamos a la conclusion que debemos investigar sobre los siguientes temas:
1. kbkdjxzckjzxbcjkzxbncjkxzbc
  1.Conectar la placa ESP32 a Wifi.
  2.Montar un servidor HTTP en el ESP32, que muestre una interfaz para:
     *Configurar el disposivo
     *Leer los datos del broker MQTT
  3.Programar los sensores (DHT11 e Infrarrojo)
  4.Enviar los datos a un servidor (por MQTT)

Aunque primordialmente debemos ver la manera de montar el servidor web dentro del ESP32, de manera que el trabajo recolectado por los sensores y la comunicacion sea eficiente.

Tuvimos las siguientes dudas/complicaciones

Definir que sensor infrarrojo y cuales/cuantas resistencias ceramicas utilizaremos. 
El segundo sensor DHT11 sera digital como el primero que obtuvimos o sera analogico.

## 25/9/23