# Tutorial: Conexión remota con FileZilla al FTP

Cómo conectarte con FileZilla al servidor FTP que levanta la camioneta en [Con. Remota (FTP)](Ajustes-Con-Remota-FTP).

## 1. Activa Con. Remota en la camioneta

1. En el dispositivo: AJUSTES → Con. Remota.
2. SEL para iniciar (si está INACTIVO).
3. Cuando quede **ACTIVO**, la pantalla muestra la red WiFi y la IP

## 2. Conéctate a la red WiFi de la camioneta

Desde tu PC, conéctate a esa red WiFi (Camioneta-Remote) como a cualquier otra.

## 3. Datos de conexión en FileZilla

Abre FileZilla y en la barra rápida (arriba) llena:

| Campo | Valor |
|---|---|
| Servidor | `192.168.4.1` |
| Usuario | `camioneta` |
| Contraseña | `camioneta` |
| Puerto | `21` |

Dale clic en **Conexión rápida**.

![Barra rapida de FileZilla con los datos de conexion](imgs/filezilla-login.png)

## 4. Usarlo

Una vez conectado vas a ver el árbol de archivos de la SD de la camioneta en el panel derecho. Podés arrastrar archivos entre tu PC (izquierda) y la camioneta (derecha) para subir o bajar archivos.

## Notas

- Solo hay un cliente FTP a la vez — si ya tenés otro programa conectado (o la terminal remota abierta), cierralo antes.
- Si la conexión se queda pegada al listar una carpeta, revisa que FileZilla esté en modo FTP pasivo (Passive), que es el modo por defecto.
- BACK en el dispositivo detiene el servicio y te desconecta.
