# Mensajes ESP NOW

Manda mensajes prehechos a otro(s) Minino(s) Reforjado(s) (o a todos los que estén cerca) por ESP-NOW, sin necesidad de red WiFi ni internet — solo que estén dentro de rango de radio.

## Cómo se usa

1. Entra desde APPS -> Mensajes ESP NOW.
2. **Elegir destino:** la pantalla muestra una lista `Todos` arriba, y debajo cada Minino Reforjado detectado (identificado por un ID de 4 caracteres hex, ej. `A3F2`).
   - UP/DOWN mueve la selección.
   - SEL confirma el destino y pasa al catálogo.
3. **Catálogo de mensajes:** con el destino ya elegido, UP/DOWN recorre una lista de mensajes prehechos:
   - Todo OK
   - Necesito ayuda
   - Reagrupar aqui
   - Objetivo visto
   - Retirada
   - Cargando bateria
4. SEL manda el mensaje seleccionado al destino elegido. Te quedas en el catálogo para mandar otro rápido.
5. Abajo de la pantalla, en vivo, se muestra el último mensaje recibido (o mandado) en la red: quién lo mandó, a quién, y el texto.
6. BACK en el catálogo regresa a elegir destino; BACK en la pantalla de elegir destino sale al menú de APPS.

## Notas

- El ESP-NOW solo está prendido mientras esta app está activa (se apaga al salir), para no chocar con el WiFi que usan otras apps del Minino Reforjado.
- `Todos` manda el mensaje a todos los Mininos Reforjados en rango. Elegir un Minino Reforjado específico de la lista lo manda solo a ese.
- La lista de destinos se arma sola conforme el Minino Reforjado va "viendo" a otros por ESP-NOW, si no aparece ninguno, puede que el otro Minino Reforjado no esté cerca o no tenga una app de mensajería abierta.

Para mandar texto libre (no solo mensajes prehechos) usa [Terminal de Mensajes](Terminal-de-Mensajes).
