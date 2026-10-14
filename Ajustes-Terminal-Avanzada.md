# Terminal Avanzada

Otra terminal por cable, separada de la de PC-Mode, pensada para configurar AP Flood, Sniffer, Captive Portal, BT Spam y la conexión WiFi — y también donde viven las demos de [ALU RISC-V](Tutorial-RISCV) y [AES](Tutorial-AES).

## Cómo se usa

1. Entra desde AJUSTES -> Terminal Avz.
2. Conecta el monitor serial de tu PC (115200 baudios).
3. Escribe `help` para ver los comandos.

## Comandos principales

| Comando | Qué hace |
|---|---|
| `help` | esta ayuda |
| `status` | resumen de toda la configuracion |
| `flood{mensaje1,mensaje2,...}` | SSIDs del AP Flood (máx. 6) |
| `floodshow` | lista los mensajes activos del AP Flood |
| `apflood interval <ms>` | intervalo del AP Flood (0 = lo más rápido) |
| `snifname <nombre>` | nombre del archivo de captura del Sniffer |
| `sniffer channel <1-13>` | canal WiFi que escucha el Sniffer |
| `snifshow` | ajustes actuales del Sniffer |
| `portalsrc auto\|embebido\|sd\|fs` | de dónde carga el HTML el Captive Portal |
| `portal ssid <nombre>` | SSID del Captive Portal |
| `portalshow` | ajustes actuales del Captive Portal |
| `btspam list` | fabricantes activos en BT Spam |
| `btspam enable\|disable <fabricante>` | activa/desactiva un fabricante del Bluetooth Spam |
| `wifi ssid <nombre>` | red a la que se une en modo STA |
| `wifi pass <clave>` | contraseña de esa red |
| `wifi mode ap\|sta` | modo WiFi de la camioneta |
| `wifi apssid <nombre>` | SSID del AP propio de la camioneta |
| `wifi appass <clave>` | contraseña del AP propio (mín. 8 caracteres) |
| `wifishow` | ajustes actuales de WiFi remoto |
| `uptime` | tiempo activo desde el último reinicio |
| `free` | memoria heap disponible |
| `echo <texto>` | repite el texto |
| `alu ...` | demo de ALU RISC-V (`alu help` para ver sus comandos) |
| `aes ...` | demo de AES-128 real (`aes help` para ver sus comandos) |
| `reboot` | reinicia el equipo |
| `clear` | limpiar pantalla |
| `exit` | salir de la terminal de ajustes |
