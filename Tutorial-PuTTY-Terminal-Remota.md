# Tutorial: Conexión a terminal remota con PuTTY

Cómo conectarte con PuTTY a la terminal remota por TCP (puerto 2323) de [Con. Remota (FTP)](Ajustes-Con-Remota-FTP), sin usar el cable USB.

## 1. Activa Con. Remota en la camioneta

1. En el dispositivo: AJUSTES → Con. Remota.
2. SEL para iniciar (si está INACTIVO).
3. Cuando quede **ACTIVO**, anota la IP que muestra (por defecto `192.168.4.1` si está en modo AP propio).

## 2. Conéctate a la red WiFi de la camioneta

Desde tu PC, conéctate a la red que la camioneta creó (estas credenciales son editables por terminal o en codigo) 
## 3. Configura PuTTY

1. Abre PuTTY.
2. Tipo de conexión: **Raw** (no uses SSH ni Telnet — la terminal remota habla texto plano sobre TCP).
3. Host Name (or IP address): `192.168.4.1`
4. Port: `2323`
5. Open.

![Configuracion de sesion Raw en PuTTY](imgs/putty-raw-config.png)

## 4. Elige el modo de terminal

Al conectar, la camioneta presenta los dos modos disponibles: 

```
1) Regular   (PC-Mode: piano, ls, cat, flood...)
2) Avanzada  (Ajustes: wifi, portal, sniffer...)
```

Escribe `1` o `2` y Enter según lo que necesites:

- **Regular** — los mismos comandos que PC-Mode por cable (ls, cat, flood, piano, etc).
- **Avanzada** — los mismos comandos que Terminal Avanzada por cable (wifi, portal, sniffer, btspam, etc — ver [Terminal Avanzada](Ajustes-Terminal-Avanzada)).

Una vez adentro, escribe `help` para ver los comandos del modo elegido.

## Notas

- Es una sola terminal remota a la vez; no la uses al mismo tiempo que el FTP si notas que se traba.
- BACK en el dispositivo cierra la conexión remota y te saca del modo.
- Si PuTTY no conecta, revisa que estés en la red WiFi de la camioneta (no en tu WiFi normal) y que el modo Con. Remota siga ACTIVO.
