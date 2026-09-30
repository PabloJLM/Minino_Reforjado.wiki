# Tutorial: Conexión remota con terminal Linux al FTP

Cómo conectarte por línea de comandos (sin FileZilla) al FTP de [Con. Remota (FTP)](Ajustes-Con-Remota-FTP), usando `curl` o el cliente `ftp` de Linux.

## 1. Activa Con. Remota y conéctate a su WiFi

Igual que en el tutorial de [FileZilla](Tutorial-FileZilla-FTP): AJUSTES → Con. Remota → SEL para iniciar, y conéctate desde tu PC a la red WiFi que crea (por defecto SSID **Camioneta-Remote**, contraseña **12345678**, IP **192.168.4.1**).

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

![Listado de archivos por FTP desde terminal Linux](imgs/linux-ftp-curl.png)

Bajar un archivo (reemplaza `archivo.txt` por el nombre real):

```
curl -u camioneta:camioneta -o archivo.txt ftp://192.168.4.1/archivo.txt
```

Subir un archivo:

```
curl -u camioneta:camioneta -T archivo.txt ftp://192.168.4.1/
```

## Con el cliente `ftp` clásico

```
ftp 192.168.4.1
```

Te va a pedir usuario y contraseña (`camioneta` / `camioneta`). Una vez adentro:

- `ls` — lista archivos
- `get archivo.txt` — descarga
- `put archivo.txt` — sube
- `bye` — cierra la conexión

Si no tenés el comando `ftp` instalado: `sudo apt install ftp`.

## Notas

- Si un comando se queda trabado (sobre todo al descargar con `get`/`curl -o`), probá forzando modo pasivo explícito, o revisa si el problema es puntual del archivo (probá con otro archivo más chico primero).
- Solo un cliente FTP a la vez — cerrá FileZilla o cualquier otra sesión antes de usar la terminal.
