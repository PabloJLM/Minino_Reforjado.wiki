# Bluetooth Spam

Manda anuncios Bluetooth que hacen aparecer los popups de emparejamiento de distintos fabricantes, como hacen herramientas tipo ESP32Marauder. Cada anuncio sale con una dirección distinta para que el celular lo vea como un dispositivo nuevo cada vez.

## Fabricantes soportados

- Apple
- Microsoft
- Samsung
- Fast Pair
- Flipper Zero (no probado)

## Cómo se usa

1. Entra a la app desde APPS -> Bluetooth Spam.
2. La pantalla muestra el fabricante actual y el estado (**ON** / **OFF**).
3. SEL inicia o detiene el anuncio.
4. Mientras está activo, va rotando automáticamente entre los fabricantes habilitados (ver abajo), cada cierto tiempo.
5. BACK sale al menú (detiene el anuncio si estaba activo).

## Elegir qué fabricantes están disponibles

Desde **Ajustes -> BT Spam** hay una lista donde se activa/desactiva cada fabricante 
Eso controla cuáles entran en la rotación de esta app.
