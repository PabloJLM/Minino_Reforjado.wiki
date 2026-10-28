# PC-Mode

Conecta el Minino Reforjado a una PC por cable USB y se maneja todo desde una terminal (monitor serial, 115200 baudios).

## Cómo se usa

1. Entra a la app desde APPS -> PC-Mode.
2. Conecta el monitor serial de tu PC al puerto del Minino Reforjado.
3. Escribe `help` para ver todos los comandos disponibles.
4. BACK en el dispositivo (o `exit`, según el comando disponible) regresa al menú.

## Comandos disponibles

| Comando | Qué hace |
|---|---|
| `help` | esta ayuda |
| `status` | estado del sistema |
| `info` | información del device |
| `rgb/R/G/B` | control de NeoPixels |
| `buzzer` | prueba del buzzer |
| `piano` | mini piano por serial (notas: DO RE MI FA SOL LA SI DO2) |
| `ls` | listar archivos de la SD |
| `cat <archivo>` | ver un archivo de la SD |
| `sdinfo` | tipo y espacio de la SD |
| `wifiscan` | escanea redes WiFi cercanas |
| `flood{...}` | SSIDs del AP Flood (máx. 6) |
| `logcap` | últimos 5 logs del portal cautivo |
| `logfull` | todos los logs del portal cautivo |
| `logclear` | borrar el log del portal cautivo |
| `logstats` | estadísticas del log |
| `uptime` | tiempo activo desde el último reinicio |
| `free` | memoria heap disponible |
| `whoami` | usuario actual |
| `uname` | info del sistema/MCU |
| `echo <texto>` | repite el texto |
| `reboot` | reinicia el equipo |
| `clear` | limpiar pantalla |
