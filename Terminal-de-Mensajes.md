# Terminal de Mensajes

Chat libre por ESP-NOW con una o más camionetas, usando el monitor serial (cable USB) como interfaz — para mandar texto libre, a diferencia de [Mensajes ESP NOW](Mensajes-ESP-NOW) que solo manda mensajes prehechos.

## Cómo se usa

1. Entra desde APPS → Terminal de Mensajes. La pantalla del dispositivo solo avisa "Ver monitor serial" — toda la interacción es por el monitor serial.
2. Abre el monitor serial de tu PC a **115200 baudios** (ver [Tutorial: Conexión serial](Tutorial-Conexion-Serial)).
3. Al entrar se imprime un banner con tu propio ID (4 caracteres hex) y la lista de comandos.
4. Escribe comandos y Enter.

## Comandos

| Comando | Qué hace |
|---|---|
| `send <texto>` | manda el texto a TODAS las camionetas en rango |
| `sendto <id_hex> <texto>` | manda el texto a una camioneta específica (usa su ID, ej. `sendto A3F2 hola`) |
| `nodes` / `ls` | lista las camionetas vivas detectadas (ID, si es directa o por cuántos saltos llega) |
| `clear` / `cls` | limpia la pantalla del monitor serial |
| `exit` | sale de la app y vuelve al menú de APPS |
| `help` / `?` | vuelve a mostrar el banner con los comandos |

Los mensajes que te llegan de otras camionetas se imprimen solos en cualquier momento (con un beep), sin que tengas que pedirlos.

BACK en el dispositivo también sale de la app, igual que escribir `exit`.

## Notas

- El ESP-NOW solo está prendido mientras esta app está activa.
- No hace falta WiFi ni internet — solo que las camionetas estén dentro de rango de radio.
- Si un mensaje no llega, revisa con `nodes`/`ls` si la otra camioneta ya fue detectada.
