# Terminal Avanzada

Otra terminal por cable, separada de la de PC-Mode, pensada para configurar AP Flood, Sniffer, Captive Portal y la conexión WiFi.

## Cómo se usa

1. Entra desde AJUSTES -> Terminal Avz.
2. Conecta el monitor serial de tu PC (115200 baudios).
3. Escribe `help` para ver los comandos.

## Comandos principales

| Comando | Qué hace |
|---|---|
| `flood{mensaje1,mensaje2,...}` | SSIDs del AP Flood (máx. 6) |
| `apflood interval <ms>` | intervalo del AP Flood (0 = lo más rápido) |
| `snifname <nombre>` | nombre del archivo de captura del Sniffer |
| `sniffer channel <1-13>` | canal WiFi que escucha el Sniffer |
| `portalsrc auto\|embebido\|sd\|fs` | de dónde carga el HTML el Captive Portal |
| `portal ssid <nombre>` | SSID del Captive Portal |
| `btspam enable\|disable <fabricante>` | activa/desactiva un fabricante del Bluetooth Spam |
| `wifi ssid <nombre>` | red a la que se une en modo STA |
| `wifi pass <clave>` | contraseña de esa red |
| `wifi mode ap\|sta` | modo WiFi de la camioneta |
| `wifi apssid <nombre>` | SSID del AP propio de la camioneta |
| `wifi appass <clave>` | contraseña del AP propio (mín. 8 caracteres) |
