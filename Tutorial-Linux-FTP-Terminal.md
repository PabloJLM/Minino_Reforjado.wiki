# Tutorial: Conexión remota con terminal Linux al FTP

> **Nota sobre el nombre:** el proyecto se llamó antes *camioneta* El nombre hace referencia a la forma del layout, parecida a una camioneta de Guatemala. Ahora se llama **Minino Reforjado**; algunas capturas de pantalla en esta wiki todavía muestran el nombre anterior.

Cómo conectarte por línea de comandos (sin FileZilla) al servidor FTP de [Con. Remota (FTP)](Ajustes-Con-Remota-FTP), usando `curl` o el cliente `ftp` de Linux.

## 1. Activa Con. Remota y conéctate a su WiFi

Igual que en el tutorial de [FileZilla](Tutorial-FileZilla-FTP): AJUSTES -> Con. Remota y conéctate desde tu PC a la red WiFi que crea, luego a la IP **192.168.4.1**

## Datos de conexión

| Campo | Valor |
|---|---|
| Servidor | `192.168.4.1` |
| Usuario | `camioneta` |
| Contraseña | `camioneta` |
| Puerto | `21` |

## Con `curl`

Listar archivos:

```
curl -u camioneta:camioneta ftp://192.168.4.1/
```

![Listado de archivos por FTP desde terminal Linux](imgs/curl1.png)

Bajar un archivo

En este caso bajaremos el archivo **"93158.png"** en el escritorio (se debe mover al directorio deseado, con cd)

```
curl -u camioneta:camioneta -o 93158.png ftp://192.168.4.1/93158.png
```
![Bajada de archivo](imgs/curl2.png)
Como podemos ver al listar despues del comando vemos que el archivo ya se encuentra en el escritorio

Subir un archivo:

Primero crearemos un archivo de prueba en el escritorio para luego subirlo usando la terminal y curl 
![Crear archivo de prueba](imgs/curl3.png)
Una vez creado el archivo procedemos a subirlo

```
curl -u camioneta:camioneta -T test_upload.txt ftp://192.168.4.1/
```
![Subir archivo de prueba](imgs/curl4.png)
Luego de haberlo subido listamos para comprobar que si se haya subido

## Con el cliente `ftp` clásico

```
ftp 192.168.4.1
```

Te va a pedir usuario y contraseña (`camioneta` / `camioneta`)
![Login con FTP](imgs/ftp1.png)

Una vez dentro podemos usar los siguientes comandos:

- `ls` — lista archivos
![ls con FTP](imgs/ftp2.png)
- `get archivo.txt` — descarga

    Para este ejemplo bajaremos el archivo **"cap1.pcap"**
    ![get con FTP](imgs/ftp3.png)

    Luego verificamos con otra terminal en el directorio (escritorio en este caso) y podemos ver que si se descargo correctamente
    ![verificacion FTP](imgs/ftp4.png)

- `put archivo.txt` — sube

    Para este ejemplo crearemos y subiremos otro archivo llamado test_upload2.py (usamos la extension de python solo para probar que cualquier tipo de archivo se puede subir)
    ![archivo de prueba ftp](imgs/ftp5.png)

    Ahora subimos el archivo 
    ![subida ftp](imgs/ftp6.png)

    Finalmente listamos para comprobar que si se subio correctamente
    ![verificacion ftp](imgs/ftp7.png)

- `bye` — cierra la conexión

    ![cerrar ftp](imgs/ftp8.png)

Si no tienes el comando `ftp` instalado, instalalo con `sudo apt install ftp` (en Ubuntu)

## Notas
- Solo hay un cliente FTP a la vez
- Debe usarse modo **FTP Pasivo**
- Con BACK se detiene el modo conexion remota

