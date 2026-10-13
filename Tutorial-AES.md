# Tutorial: Demo de cifrado y descifrado AES en ESP32 

## Qué necesitas
- Una ESP32 con unidad criptografica de hardware
- Cable USB a la camioneta o su conexion remota
- Un monitor serial: el de Arduino IDE, PuTTY, o `screen`/`minicom` en Linux.
## Velocidad

La camioneta funciona a **115200 baudios**, 8N1 (8 bits, sin paridad, 1 bit de parada). 

*Esta velocidad aplica a todas las terminales por cable del dispositivo*

## Usando el puerto serial 
1. Conecta el cable USB.
2. Utiliza el puerto serial que prefieras (en este ejemplo se usara *PUTTY* )
3. Configura el puerto serial como se menciona anteriormente, tomando en cuenta la velocidad y el puerto seleccionado
![Configuracion de sesion Serial en PuTTY](imgs/configputty1.png)
![Configuracion de sesion Serial en PuTTY](imgs/configputty2.png)

4. Open.
![Conexion a Putty](imgs/aes1.png)

5. Escribe `help` para ver todos los comandos disponibles.
![Comandos](imgs/aes2.png)

6. Escribe el comando que desees usar

## Comandos disponibles

| Comando | Qué hace |
|---|---|
| `aes help` | esta ayuda |
| `aes msg <texto>` | mensaje a cifrar (hasta 16 caracteres) |
| `aes key 0\|1\|<hex>` | clave: preset 0/1, o 32 hex (16 bytes) |
| `aes show` | mensaje y clave actuales |
| `aes run` | cifra y descifra el mensaje actual (resumen) |
| `aes steps` | cifrado ronda por ronda: SubBytes/ShiftRows/MixColumns/AddRoundKey |
| `aes keysteps` | expansión de la clave (key schedule) paso a paso |
| `aes attempts` | intentos con claves casi correctas (se ve el texto que dan, todo mal) |
| `aes avalanche` | mismo mensaje, 1 bit distinto -> cifrado totalmente distinto |
| `clear` | limpiar pantalla |



## Demo de cifrado paso a paso 
Para esta demostracion vamos a cifrar el mensaje `Hola mundo!` y veremos como es que paso a paso se va cifrando segun el cifrado [AES](https://www.geeksforgeeks.org/computer-networks/advanced-encryption-standard-aes/)

