# Tutorial: Mensajería ESP-NOW entre camionetas

Cómo mandar mensajes entre dos (o más) camionetas usando ESP-NOW, sin WiFi ni internet — solo necesitan estar cerca una de otra.

## Qué necesitas

- Dos o más camionetas encendidas y en rango de radio (unos cuantos metros, sin paredes gruesas de por medio).
- Para [Terminal de Mensajes](Terminal-de-Mensajes) además necesitas cable USB y un monitor serial en al menos una de las camionetas (ver [Tutorial: Conexión serial](Tutorial-Conexion-Serial)).

## Opción A: mensajes prehechos rápidos

Usa [Mensajes ESP NOW](Mensajes-ESP-NOW) cuando solo necesitas avisar algo rápido del catálogo (Todo OK, Necesito ayuda, Reagrupar aqui, etc), sin cable.

1. En cada camioneta que quieras que participe: APPS → Mensajes ESP NOW.
2. En la pantalla de elegir destino, esperá un momento a que aparezcan las demás camionetas detectadas (se identifican por un ID de 4 caracteres).
3. Elegí `Todos` (para avisar a todas) o una camioneta específica de la lista, y dale SEL.
4. En el catálogo, UP/DOWN para elegir el mensaje y SEL para mandarlo.
5. En la otra(s) camioneta(s), el mensaje recibido aparece solo, abajo de su propia pantalla (si también tienen la app abierta).

## Opción B: chat de texto libre

Usa [Terminal de Mensajes](Terminal-de-Mensajes) cuando necesitas mandar texto libre, no solo del catálogo.

1. Conecta por cable USB la camioneta desde la que vas a escribir, y abre el monitor serial a 115200 baudios.
2. En esa camioneta: APPS → Terminal de Mensajes.
3. Anota tu propio ID que aparece en el banner (lo vas a necesitar si alguien te quiere mandar un mensaje directo con `sendto`).
4. En la otra camioneta, entra también a Terminal de Mensajes (con su propio cable/monitor) o a Mensajes ESP NOW — cualquiera de las dos apps participa en la misma red de mensajería.
5. Para mandar a todas: `send hola a todos`
6. Para mandar a una camioneta específica: `sendto <su_ID> hola directo` (usa `nodes` o `ls` primero para ver los IDs disponibles).
7. Los mensajes que te lleguen se imprimen solos en el monitor serial, con un beep.
8. `exit` o BACK para salir cuando termines.

## Notas generales

- El ESP-NOW solo está activo mientras cualquiera de las dos apps de mensajería está abierta — no funciona en segundo plano ni mientras estás en otra app.
- No hace falta que las camionetas estén en la misma red WiFi ni que tengan internet.
- Si una camioneta no aparece en la lista de destinos o en `nodes`/`ls`, confirma que esté encendida, cerca, y con alguna de las dos apps de mensajería abierta en ese momento.
