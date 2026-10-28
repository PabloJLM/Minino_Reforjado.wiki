# Con. Remota (FTP)

Conecta el Minino Reforjado a WiFi (crea su propio AP) y levanta un servidor FTP más una terminal remota por TCP (puerto 2323), para manejar el dispositivo sin cable.

## Cómo se usa

1. Entra desde AJUSTES → Con. Remota.
2. Si está **INACTIVO**, SEL la inicia.
3. Al quedar **ACTIVO** ("Modo: AP") se muestra la IP para conectarse.
4. Conéctate a esa red WiFi desde tu PC (o software como FileZilla / la terminal remota) usando esa IP.
5. BACK detiene el servicio (si está activo) y sale al menú.

## Terminal remota (puerto 2323)

Además del FTP, ese mismo modo ofrece una terminal por TCP con dos modos, elegibles al conectarte:

- **Regular** — comandos básicos, similares a los de PC-Mode.
- **Avanzada** — comandos de configuración, similares a los de Terminal Avanzada.

## LabVIEW

Se está armando un gestor en LabVIEW para usar esta conexión (FTP + terminal remota) desde una interfaz en PC, en vez de un cliente FTP genérico o la terminal a mano (aun en proceso)
