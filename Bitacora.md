> **Registro de labores hechas y problemas encontrados:**
## 18/9/23
Se hizo entrega de un sensor digital DHT11 y una placa ESP32.

Realizamos una corrección del plan de proyecto en conjunto con Fernando del cual se deben realizar las siguientes correcciones/mejoras:

1. Introducción:
> * "Telgopor" no hacer tanto énfasis en el material aislante térmico, sino entenderlo como un **Lugar Aislado**
> * Si bien una de las ideas principales es el **Monitoreo**, también debemos hacer foco en el **Control**


## 21/9/23
En el día de la fecha tuvimos una reunión de manera de definir las tareas próximas a realizar. Llegamos a la conclusión que debemos investigar sobre los siguientes temas:

1. Conectar la placa ESP32 a Wifi.
2. Montar un servidor HTTP en el ESP32, que muestre una interfaz para:
> * Configurar el dispositivo
>
![Captura de pantalla 2023-07-12 133711](https://github.com/JandroMejia97/heat-isolation-esp32/assets/111906750/aca460d9-78be-4132-a5aa-de84a99300cb)
 * Leer los datos del bróker MQTT
3. Programar los sensores (DHT11 e Infrarrojo)
4. Enviar los datos a un servidor (por MQTT)

Aunque primordialmente debemos ver la manera de montar el servidor web dentro del ESP32, de manera que el trabajo recolectado por los sensores y la comunicación sea eficiente.

***

Tuvimos las siguientes dudas/complicaciones

Definir que sensor infrarrojo y cuales/cuantas resistencias ceramicas utilizaremos. 
El segundo sensor DHT11 sera digital como el primero que obtuvimos o sera analogico.

## 25/9/23