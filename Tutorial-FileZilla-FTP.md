# Tutorial: Conexión remota con FileZilla al FTP

> **Nota sobre el nombre:** el proyecto se llamó antes *camioneta* El nombre hace referencia a la forma del layout, parecida a una camioneta de Guatemala. Ahora se llama **Minino Reforjado**; algunas capturas de pantalla en esta wiki todavía muestran el nombre anterior.

Cómo conectarte con FileZilla al servidor FTP que levanta el Minino Reforjado en [Con. Remota (FTP)](Ajustes-Con-Remota-FTP).

## 1. Activa Con. Remota en el Minino Reforjado

1. En el dispositivo: AJUSTES -> *Con. Remota*
2. Activa la conexion remota
3. Cuando quede **ACTIVO**, la pantalla muestra la red WiFi y la IP

## 2. Conéctate a la red WiFi del Minino Reforjado

Desde tu PC, conéctate a esa red WiFi *MininoReforjado-Remote* (la SSID es configurable)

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

Una vez conectado vas a ver el árbol de archivos de la SD del Minino Reforjado en el panel derecho. 
Aca ya se pueden pasar archivos entre la pc local (izquierda) y el Minino Reforjado (derecha).

![Arbol filezilla](imgs/filezilla2.png)

## 5. Transferencia de archivos
### PC local -> Minino Reforjado
Una vez establecida la conexion, pasaremos un archivo desde nuestra PC hacia el Minino Reforjado 
Para este ejemplo usaremos el siguiente archivo: **"93158.png"**, lo seleccionamos en el arbol 
![seleccion local](imgs/filezilla3.png)

Hacemos doble click y veremos como se sube el archivo y aparece en el arbol correspondiente del Minino Reforjado
![subida local](imgs/filezilla4.png)



### Minino Reforjado -> PC local 
Para pasar archivos desde el Minino Reforjado hacia la pc local es la misma logica que se uso para el proceso anterior, seleccionamos y doble click, para este ejemplo descargaremos el archivo **"camioneta.pdf"** en el escritorio de la pc local 
![seleccion Minino Reforjado](imgs/filezilla5.png)
![bajada Minino Reforjado](imgs/filezilla6.png)
## Notas

- Solo hay un cliente FTP a la vez
- Debe usarse modo **FTP Pasivo**
- Con BACK se detiene el modo conexion remota
