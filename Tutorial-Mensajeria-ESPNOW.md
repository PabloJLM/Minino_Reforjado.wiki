# Tutorial: Mensajería ESP-NOW entre Mininos Reforjados

> **Nota sobre el nombre:** el proyecto se llamó antes *camioneta* El nombre hace referencia a la forma del layout, parecida a una camioneta de Guatemala. Ahora se llama **Minino Reforjado**; algunas capturas de pantalla en esta wiki todavía muestran el nombre anterior.

Cómo mandar mensajes entre dos (o más) Mininos Reforjados usando ESP-NOW, sin WiFi ni internet, solo necesitan estar en rango entre si

## Qué necesitas

- Dos o más Mininos Reforjados encendidos y en rango de radio
- Para [Terminal de Mensajes](Terminal-de-Mensajes) además necesitas cable USB y un monitor serial en al menos uno de los Mininos Reforjados (ver [Tutorial: Conexión serial](Tutorial-Conexion-Serial)).

## Opción A: mensajes prehechos rápidos

Usa [Mensajes ESP NOW](Mensajes-ESP-NOW) cuando solo necesitas avisar algo rápido del catálogo (Todo OK, Necesito ayuda, Reagrupar aqui, etc), sin cable.

Primero, se debe entender que cada Minino Reforjado tiene su propia direccion MAC, puede ser obtenida de diversas formas.
En este caso ya sabemos las direcciones MAC de los dos Mininos Reforjados que usaremos:

![ID de Mininos Reforjados](imgs/ESPNOW1.png)

1. En cada Minino Reforjado que quieras que participe: APPS -> Mensajes ESP NOW.
![apps Mininos Reforjados](imgs/ESPNOW2.png)

2. En la pantalla de elegir destino, esperá un momento a que aparezcan los demás Mininos Reforjados detectados 
![Mensajeria](imgs/ESPNOW3.png)

3. Elige `Todos` (para avisar a todos) o un Minino Reforjado específico de la lista
4. En el catálogo, UP/DOWN para elegir el mensaje y SEL para mandarlo.
![Send](imgs/ESPNOW4.png)

5. En el/los otro(s) Minino(s) Reforjado(s), el mensaje recibido aparece solo, abajo de su propia pantalla (si también tienen la app abierta).
![Send](imgs/ESPNOW5.png)

## Opción B: chat de texto libre

Usa [Terminal de Mensajes](Terminal-de-Mensajes) cuando se deba enviar un mensaje personalizado 

![terminal tx](imgs/ESPNNOW6.jpeg)

1. Conecta por cable USB el Minino Reforjado desde el que vas a escribir, y abre el monitor serial a 115200 baudios.
2. En ese Minino Reforjado: APPS -> Terminal de Mensajes.
![Config](imgs/ESPNOW8.png)

3. Anota tu propio ID que aparece en el banner 
![Config](imgs/ESPNOW9.png)
4. En el otro Minino Reforjado, entra también a Terminal de Mensajes o a Mensajes ESP NOW (cualquiera de las dos apps participa en la misma red de mensajería)
![terminal tx](imgs/ESPNNOW6.jpeg)
![terminal rx](imgs/ESPNOW7.jpeg)

5. Para mandar a todas: `send hola a todos`
- Viendo el mensaje en el Minino Reforjado
![desde cam](imgs/ESPNOW10.png)

- Viendo el mensaje en la terminal
![desde term](imgs/ESPNOW11.png)


6. Para mandar a un Minino Reforjado específico: `sendto <su_ID> hola directo` (usa `nodes` o `ls` primero para ver los IDs disponibles).

- Usando ls o nodes
![ls](imgs/ESPNOW12.png)

- Send especifico (6AD8 -> 6ADC)
![send esp](imgs/ESPNOW13.png)


7. Los mensajes que te lleguen se imprimen solos en el monitor serial, con un beep.
8. `exit` o BACK para salir cuando termines.
![EXIT](imgs/ESPNOW14.png)



## Notas generales

- El ESP-NOW solo está activo mientras cualquiera de las dos apps este abierta no funciona en segundo plano ni mientras estás en otra app.
- No hace falta que los Mininos Reforjados estén en la misma red WiFi ni que tengan internet.
- Si un Minino Reforjado no aparece en la lista de destinos o en `nodes`/`ls`, confirma que esté encendido, cerca, y con alguna de las dos apps