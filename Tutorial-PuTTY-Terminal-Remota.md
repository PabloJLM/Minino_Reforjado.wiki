# Tutorial: Conexión a terminal remota con PuTTY

> **Nota sobre el nombre:** el proyecto se llamó antes *camioneta* El nombre hace referencia a la forma del layout, parecida a una camioneta de Guatemala. Ahora se llama **Minino Reforjado**; algunas capturas de pantalla en esta wiki todavía muestran el nombre anterior.

Cómo conectarte con PuTTY a la terminal remota por TCP (puerto 2323) de [Con. Remota (FTP)](Ajustes-Con-Remota-FTP), sin usar el cable USB.

## 1. Activa Con. Remota en el Minino Reforjado

1. En el dispositivo: AJUSTES -> Con. Remota.
2. Iniciar la conexion
3. Conectarte al Wifi del Minino Reforjado

## 2. Configura PuTTY

1. Abre PuTTY.
2. Tipo de conexión: **Raw** (no usar SSH ni Telnet, la terminal remota usa texto sobre TCP).
3. Host Name (or IP address): `192.168.4.1`
4. Port: `2323`
5. Open.

![Configuracion de sesion en PuTTY](imgs/remota1.png)

## 3. Elige el modo de terminal

Al conectar, el Minino Reforjado presenta los dos modos disponibles: 

![seleccion de modos](imgs/remota2.png)

Escribe `1` o `2` y Enter según la terminal que se vaya a usar

### Regular
los mismos comandos que PC-Mode por cable (ls, cat, flood, piano, etc) 

Para mas informacion ver [PC-Mode](PC-Mode)

![regular](imgs/remota3.png)


### Avanzada
los mismos comandos que Terminal Avanzada por cable (wifi, portal, sniffer, btspam, etc)

Para mas informacion ver [Terminal Avanzada](Ajustes-Terminal-Avanzada)

![avanzada](imgs/remota4.png)


## Notas

- Es una sola terminal remota a la vez, no debe usarse al mismo tiempo que el FTP

