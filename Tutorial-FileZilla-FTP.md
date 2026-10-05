# Tutorial: Conexión remota con FileZilla al FTP

Cómo conectarte con FileZilla al servidor FTP que levanta la camioneta en [Con. Remota (FTP)](Ajustes-Con-Remota-FTP).

## 1. Activa Con. Remota en la camioneta

1. En el dispositivo: AJUSTES -> *Con. Remota*
2. Activa la conexion remota
3. Cuando quede **ACTIVO**, la pantalla muestra la red WiFi y la IP

## 2. Conéctate a la red WiFi de la camioneta

Desde tu PC, conéctate a esa red WiFi *Camioneta-Remote* (la SSID es configurable)

## 3. Datos de conexión en FileZilla

Abre FileZilla y en la barra rápida (arriba) llena:

| Campo | Valor |
|---|---|
| Servidor | `192.168.4.1` |
| Usuario | `camioneta` |
| Contraseña | `camioneta` |
| Puerto | `21` |

Dale clic en **Conexión rapida**.

![Barra rapida de FileZilla con los datos de conexion](imgs/filezilla1.png)

## 4. Arboles de archivos

Una vez conectado vas a ver el árbol de archivos de la SD de la camioneta en el panel derecho. 
Aca ya se pueden pasar archivos entre la pc local (izquierda) y la camioneta (derecha).

![Arbol filezilla](imgs/filezilla2.png)

## 5. Transferencia de archivos
### PC local -> Camioneta
Una vez establecida la conexion, pasaremos un archivo desde nuestra PC hacia la camioneta 
Para este ejemplo usaremos el siguiente archivo: **"93158.png"**, lo seleccionamos en el arbol 
![seleccion local](imgs/filezilla3.png)

Hacemos doble click y veremos como se sube el archivo y aparece en el arbol correspondiente de camioneta
![subida local](imgs/filezilla4.png)



### Camioneta -> PC local 
Para pasar archivos desde la camioneta hacia la pc local es la misma logica que se uso para el proceso anterior, seleccionamos y doble click, para este ejemplo descargaremos el archivo **"camioneta.pdf"** en el escritorio de la pc local 
![seleccion camioneta](imgs/filezilla5.png)
![bajada camioneta](imgs/filezilla6.png)
## Notas

- Solo hay un cliente FTP a la vez
- Debe usarse modo **FTP Pasivo**
- Con BACK se detiene el modo conexion remota
