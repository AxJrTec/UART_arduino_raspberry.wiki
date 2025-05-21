# Esperados
## Transmisión y recepción
- Se espera que el Arduino Uno envíe todos los mensajes a través de la comunicación UART.
- Se espera que la Raspberry Pi 4 reciba todos los datos y pueda mostrarlos por terminal.

## Integridad del mensaje recibido
- El mensaje enviado por el Arduino Uno debe ser el mismo que es mostrado por la Raspberry Pi 4.
- No hay interrupciones durante la transmisión del mensaje y son recibidos en el tiempo esperado.

# Obtenidos
Al ejecutar el script de python en la Raspberry, podemos ver que se conecta correctamente con Arduino Uno gracias al mensaje **/dev/ttyACM0**. Después de este mensaje, la Raspberry Pi 4 comienza a recibir todos los mensajes por parte del Arduino Uno y mostrándolos por terminal.

![Screenshot 2025-05-20 084653](https://github.com/user-attachments/assets/02991653-9125-4edd-aa06-f53b9d7110ed)

Durante todo este proceso, pudimos verificar que todos los resultados esperados fueron los mismos que los resultados obtenidos donde cada mensaje fue enviado y recibido correctamente sin interrupciones o corrupciones y en el tiempo establecido de 1 segundo.