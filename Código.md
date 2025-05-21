# Arduino Uno

Importamos la biblioteca principal de Arduino, que nos permite usar funciones como **Serial.begin()**. Asi mismo importamos **<util/delay.h>** para poder utilizar la función **_delay_ms()** que sirve para generar pausas durante la ejecución.

```c++
#include <Arduino.h>
#include <util/delay.h>
```

En el **setup()** inicializamos la comunicación Serial mediante la función **Serial.begin()** con una velocidad de **9600** baudios, permitiendo la comunicación con la Raspberry.

```c++
void setup() {
    Serial.begin(9600);
}
```

El **loop()** se ejecutará infinitamente, aquí definiremos los 7 mensajes a enviar por parte del Arduino con un delay de 1000ms lo que es equivalente a 1 segundo. En este caso la función **Serial.println()** imprime el mensaje seguido de un salto de línea **\n**. Este salto es importante para que la Raspberry reciba línea por línea el mensaje del Arduino Uno sin necesidad de declarar el tamaño del string a recibir.

```c++
void loop() {
    Serial.println("Una vez un barco quiso navegar");
    _delay_ms(1000);
    Serial.println("Su nombre era la tetera del mar");
    _delay_ms(1000);
    Serial.println("El viento soplo y su proa hundio");
    _delay_ms(1000);
    Serial.println("Remar, chicos, a remar");
    _delay_ms(1000);
    Serial.println("Pronto el ballenero vendra");
    _delay_ms(1000);
    Serial.println("Y azucar, y te, y ron traera");
    _delay_ms(1000);
    Serial.println("Cuando cese nuestro cantar");
    _delay_ms(1000);
}
```

# Raspberry Pi 4

Se importa la librería **pyserial** la cual es necesaria para manejar la comunicación UART en Python. Así mismo, importamos la librería **time** que nos permite usar pausas en python **time.sleep()** asegurando de esta forma que exista una sobrecarga en la lectura de los datos.

```python3
import serial
import time
```

Configuramos el puerto serie donde:
- **/dev/ttyACM0**: Es la dirección del puerto donde está conectado el Arduino Uno (esto puede variar).
- **9600**: Es la velocida de transmisión (baud rate), la cual debe ser la misma que establecimos para el código del Arduino Uno.

```python3
puerto_Serial = serial.Serial('/dev/ttyACM0', 9600)
```

Este mensaje solo es para verificar que el puerto esta activo, para ello imprimimos el nombre del puerto serie que se está utilizando.

```python3
print(puerto_Serial.name)
```

Creamos un bucle infinito que mantiene la ejecución del código, dentro del bucle, definimos una variable "mensaje" donde se almacenara el mensaje enviado por el Arduino Uno. Para ello usamos la función **puerto_Serial.readline()** la cual lee un mensaje hasta encontrarse con un salto de línea **\n**. Una vez leído el mensaje usamos **.decode('utf-8')** que convierte los bytes recibidos en un texto legible. Por último, con **.rstrip()** eliminamos los espacios en blanco y caracteres de nueva línea innecesarios.

```python3
while True:
    mensaje = puerto_Serial.readline().decode('utf-8').rstrip()
    print(mensaje)
    time.sleep(1)
```

Cuando se ha procesado el mensaje, lo imprimimos por terminal con **print(mensaje)** y mandamos a dormir por un segundo el programa **time.sleep(1)** en espera del siguiente mensaje.