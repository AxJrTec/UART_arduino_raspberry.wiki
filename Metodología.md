### Diseño de la Solución
- Arduino Uno: Se programa para la transmisión de datos (7 mensajes diferentes) de manera continua por el puerto Serial cada 1 segundo.
- Raspberry Pi 4: Se ejecuta el script en Python que activa la comunicación serial por parte de la Raspberry Pi 4 para recibir y procesar los datos enviados por el Arduino Uno. Este script permanecerá en un bucle y recibirá el mensaje por parte del Arduino Uno cada 1 segundo.

### Entradas y Salidas
- Entrada: Datos enviados por el Arduino Uno cada segundo.
- Salida: Datos recibidos y visualizados en la Raspberry Pi 4 por medio de la terminal.

### Condiciones de Operación
- Definimos la velocidad de transmisión (baud rate) en 9600 baudios para ambos dispositivos.
- Establecemos una conversión de datos a UTF-8 para garantizar una interpretación correcta.
- Implementación de pausas de 1 segundo para evitar sobrecarga en la recepción.