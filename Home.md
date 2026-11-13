![Banner](imgs/camioneta-menu.png)

Guía de uso de cada app y ajuste del **Minino Reforjado**.

> **Nota sobre el nombre:** el proyecto se llamó antes *camioneta*. El nombre hacía referencia a la forma del layout, parecida a una camioneta de Guatemala. Ahora se llama **Minino Reforjado**; algunas capturas de pantalla en esta wiki todavía muestran el nombre anterior.

## Qué es

El Minino Reforjado es un dispositivo portátil para pruebas de seguridad WiFi y Bluetooth, basado en un **ESP32-C6**. Tiene pantalla OLED, 4 botones de navegación, buzzer, 9 NeoPixels, GPS y lector de SD, y no necesita PC ni conexión a internet para funcionar — todo se maneja desde su propia pantalla y botones, aunque varias apps también se pueden controlar por cable o por WiFi desde una PC.

Es un proyecto educativo de ciberseguridad hecho en Tesla Lab (Universidad Galileo): sirve para mostrar en vivo cómo funcionan ataques y técnicas comunes contra redes WiFi y Bluetooth (portales cautivos, flood de APs, spam de Bluetooth, sniffing de paquetes) y también para experimentar con RISC-V (la ALU corre nativamente en el C6, que es RISC-V) y con AES-128 usando el acelerador criptográfico de hardware del chip.

El hardware es conceptualmente igual al de [Minino](https://github.com/EDtheMaker/minino) de Electronic Cats, pero el layout físico y **todo el firmware son propios e independientes** (no es un fork en GitHub).

## Hardware

- **MCU:** ESP32-C6-WROOM-1U (antena externa por U.FL)
- **Pantalla:** OLED SH1106 128x64, I2C
- **GPS:** ATGM336H-6N-74, 115200 baudios (antena pasiva + LNA)
- **NeoPixel:** 9 LEDs
- **Botones:** SELECT, UP, DOWN, BACK
- Buzzer, lector de tarjeta SD
- Alimentación: 2x celda 18650 vía PMIC/cargador + LDO a 3.3V
- Queda un header libre (3V3, TX, RX, GND, GPIO10, GND) para add-ons externos

Detalle completo de pines, esquemático y propuestas de mejora de hardware: ver el [README](https://github.com/PabloJLM/Minino_Reforjado#readme) del repo y [HARDWARE.md](https://github.com/PabloJLM/Minino_Reforjado/blob/main/HARDWARE.md).

## Cómo está armado el firmware

Proyecto en **PlatformIO** (framework Arduino, board `esp32-c6-devkitc-1`). Cada pantalla del menú es un par de funciones `screenXLoop()` despachadas desde un `switch(currentScreen)` en `src/main.cpp`, con su entrada correspondiente en el `enum Screen` de `include/config.h`. El código está organizado en `lib/` por categoría: `Apps/` (las apps del menú), `Ajustes/` (pantallas de configuración), `Ayuda/` (pantallas de ayuda), `Drivers/` (lógica de bajo nivel reutilizable: AES, ALU RISC-V, mesh ESP-NOW, FTP, NeoPixel, buzzer, settings) y `Estaticos/` (splash y créditos).

Navegación en el dispositivo: **SELECT, UP, DOWN, BACK**.

```
MENU
├── APPS
│   ├── Wifi Captive Portal
│   ├── AP Flood
│   ├── Bluetooth Spam
│   ├── GPS Position
│   ├── Wardriving        (reservado, sin programar)
│   ├── Sniffer
│   ├── PC-Mode
│   ├── BLE Scanner
│   ├── Mensajes ESP-NOW
│   ├── Terminal de Mensajes
│   ├── ALU RISC-V
│   └── AES Demo
├── AJUSTES
│   ├── Configuracion
│   ├── SD Storage
│   ├── NEOPIXEL
│   ├── Terminal Avanzada
│   ├── BT Spam
│   └── Con. Remota (FTP)
├── CREDITOS
└── AYUDA
```

## Apps

| App | Qué hace |
|---|---|
| [Wifi Captive Portal](Wifi-Captive-Portal) | Crea un AP con portal cautivo (HTML/CSS editable por SD) para pruebas de ingeniería social; registra quién se conecta en un log. |
| [AP Flood](AP-Flood) | Llena el entorno de redes WiFi falsas con nombres configurables. |
| [Bluetooth Spam](Bluetooth-Spam) | Manda anuncios BLE que disparan los popups de emparejamiento de Apple/Microsoft/Samsung/etc, con MAC distinta cada vez. |
| [GPS Position](GPS-Position) | Muestra la posición en vivo del módulo GPS. |
| [Wardriving](Wardriving) | Reservado en el menú, todavía sin programar (depende del GPS). |
| [Sniffer](Sniffer) | Captura paquetes WiFi del ambiente y los guarda en la SD. |
| [PC-Mode](PC-Mode) | Controla el dispositivo entero desde una terminal por cable USB. |
| [BLE Scanner](BLE-Scanner) | Busca y lista dispositivos Bluetooth cercanos (MAC). |
| [Mensajes ESP-NOW](Mensajes-ESP-NOW) | Manda mensajes prehechos a otros Mininos Reforjados cercanos por ESP-NOW, sin WiFi ni internet. |
| [Terminal de Mensajes](Terminal-de-Mensajes) | Chat libre (texto propio) por ESP-NOW vía monitor serial. |
| [ALU RISC-V](Tutorial-RISCV) | ALU de 8 bits en ensamblador RISC-V, corriendo nativamente en el C6; modo simple en pantalla o avanzado por terminal serial/TCP. |
| [AES Demo](Tutorial-AES) | Cifrado/descifrado AES-128 real con el acelerador de hardware del C6: pasos del cifrado, intentos de clave y efecto avalancha. |

## Ajustes

| Ajuste | Qué hace |
|---|---|
| [Configuracion](Ajustes-Configuracion) | Splash, patrón de color de los NeoPixels, brillo, reset de fábrica. |
| [SD Storage](Ajustes-SD-Storage) | Administrador de archivos de la SD por WiFi, accesible desde navegador (HTML/CSS personalizable). |
| [NEOPIXEL](Ajustes-NEOPIXEL) | Control manual del color de los NeoPixels. |
| [Terminal Avanzada](Ajustes-Terminal-Avanzada) | Terminal por cable para configurar AP Flood, Sniffer, Captive Portal, BT Spam, WiFi remoto y las demos de ALU/AES. |
| [BT Spam](Ajustes-BT-Spam) | Activa/desactiva qué fabricantes entran en la rotación de Bluetooth Spam. |
| [Con. Remota (FTP)](Ajustes-Con-Remota-FTP) | Levanta AP + servidor FTP + terminal remota por TCP (puerto 2323), para manejar el dispositivo sin cable. |

## Tutoriales

- [Tutoriales (conexión serial, FTP, terminal remota, SD)](Tutoriales)

## Addons

- [Addons (módulos externos por UART / PCB dedicada)](Addons)

## Problemas conocidos

- **GPS Position:** el módulo prende y da señal, pero no está confirmado que la pantalla muestre bien la posición.
- **Wardriving:** reservado en el menú pero sin programar, por los mismos problemas de GPS.
