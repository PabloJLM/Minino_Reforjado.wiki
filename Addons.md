# Addons

Módulos externos que se le pueden agregar a la camioneta por UART (directo) o por PCB dedicada (con un microcontrolador puente hacia UART cuando el módulo no habla UART nativamente).

Cada módulo tiene un espacio para foto — reemplaza `PON_AQUI_EL_LINK_DE_LA_FOTO` por el link de la imagen.

## Addons con módulos comerciales (UART)

### LORA

Comunicación inalámbrica de largo alcance (varios kilómetros) y bajo consumo, ideal para telemetría o mensajería entre camionetas sin depender de WiFi.

**Módulo RYLR998**

![RYLR998](https://img.pacifiko.com/PROD/resize/1/1000x1000/NjZkOTQ5Mz.jpg)

- https://www.pacifiko.com/compras-en-linea/reyax-rylr998-uart-interface-868-915-mhz-lora-module-with-antenna-fcc-ce-ncc-certification
- https://www.dfrobot.com/product-1669.html

**Módulo RYLR896**

![RYLR896](https://m.media-amazon.com/images/I/41KYtRSkaZL._AC_.jpg)

- https://www.amazon.com/-/es/REYAX-RYLR896-M%C3%B3dulo-SX1276-Comando/dp/B07NB3BK5H

### USB HID

Convierte comandos recibidos por UART en eventos de teclado/mouse USB — permite automatizar entradas en una PC conectada por cable, sin drivers.

**Módulo CH9329**

![CH9329](https://m.media-amazon.com/images/I/41-YzM99hIL._SX522_.jpg)

- https://www.amazon.com/-/es/versi%C3%B3n-teclado-completo-Driverless-desarrollo/dp/B0G1KP52PY
- https://guatemaladigital.com/CH9329-Module---UARTTTL-to-USB-HID-Converter-for-Keyboard-and-Mouse-No-Drivers-Needed-for-Game-Development/Producto/30727839

### RFID/NFC

Lee y escribe tarjetas/tags RFID y NFC de 13.56MHz.

**Módulo PN532**

![PN532](https://oxdea.gt/wp-content/uploads/2020/11/M%C3%B3dulo-Lector-RFID-NFC-13.56MHz-PN532.png)

- https://www.dfrobot.com/product-1917.html
- https://oxdea.gt/product/modulo-lector-rfid-nfc-13-56mhz-pn532/

### Fibra Óptica

Transmite datos por fibra óptica en vez de cobre — inmune a interferencia electromagnética y útil para distancias largas.

![Fibra Optica](https://dfimg.dfrobot.com/enshop/TEL0153/TEL0153_Main_01.jpg)

- https://www.dfrobot.com/product-2588.html

### 4G (llamadas/SMS/datos móviles)

Agrega conectividad celular a la camioneta: llamadas, SMS y datos móviles sin depender de WiFi.

![Modulo 4G](https://dfimg.dfrobot.com/enshop/TEL0163/TEL0163_Main_01.jpg)

- https://www.dfrobot.com/product-2802.html

### Impresora térmica

Imprime tickets o etiquetas sin tinta (térmico), útil para recibos o códigos QR impresos en el momento.

![Impresora termica](https://m.media-amazon.com/images/I/61sAwn4qzhL._AC_SL1500_.jpg)

- https://www.amazon.com/-/es/Impresora-integrada-impresi%C3%B3n-registradora-autoservicio/dp/B0FCXQPB4V
- https://www.amazon.com/-/es/Impresora-integrada-interfaz-impresi%C3%B3n-etiquetas/dp/B0CJYBRK3M

### Lector de códigos de barras/QR

Escanea códigos de barras y QR y entrega el resultado como si fuera texto tecleado (o por UART).

![Lector QR barras](https://m.media-amazon.com/images/I/51igMYawHXL._AC_SL1001_.jpg)

- https://www.amazon.com/Bloepum-Barcode-Scanner-Reader-Reminding/dp/B0F4R3R6YK

### RS485

Protocolo serial diferencial de largo alcance y multipunto, muy usado en automatización industrial — permite varios dispositivos en el mismo bus.

![RS485](https://m.media-amazon.com/images/I/61mytDx3I3L._AC_SX466_.jpg)

- https://oxdea.gt/product/modulo-max485-conversor-rs485-a-serial-ttl/
- https://www.amazon.com/max485/s?k=max485

### Reconocimiento de voz

Reconoce comandos de voz preentrenados y los traduce a comandos por UART.

![Reconocimiento de voz](https://oxdea.gt/wp-content/uploads/2020/06/19020-4.jpg)

- https://oxdea.gt/product/modulo-de-reconocimiento-de-voz-v3-1-elechouse/
- https://www.amazon.com/-/es/Rakstore-reconocimiento-compatible-Arduino-precisi%C3%B3n/dp/B09D3WHHKN

### Sensores de distancia (radar de microondas, ultrasonido, LIDAR)

Miden la distancia a un objeto usando distintas tecnologías: radar de microondas, ultrasonido o LIDAR (láser).

![Sensores de distancia](https://dfimg.dfrobot.com/enshop/SEN0340/SEN0340_Main_01.jpg)

- https://www.dfrobot.com/product-1882.html
- https://www.dfrobot.com/product-325.html
- https://www.dfrobot.com/product-1995.html
- https://www.adafruit.com/product/4019

### Sensor de luz UV

Mide intensidad de luz ultravioleta (UVA/UVB), disponible en versión UART o analógica.

**UART**

![Sensor UV UART](https://dfimg.dfrobot.com/enshop/SEN0540/SEN0540_Main_01.jpg)

- https://uelectronics.com/producto/gravity-ltr390-sensor-de-luz-uv-280nm-430nm-uva-uvb-sen0540/

**Analógico**

- https://www.electronicadiy.com/products/sensor-de-luz-ultravioleta-uvguva-s12sd

### Sensor de huellas digitales

Captura y compara huellas dactilares para autenticación.

![Sensor de huellas](https://dfimg.dfrobot.com/enshop/SEN0348/SEN0348_Main_01.jpg)

- https://www.dfrobot.com/product-2051.html

### Sensor de presencia humana

Detecta si hay una persona cerca usando radar de milimétricas (mmWave), incluso si está quieta (a diferencia de un PIR normal).

![Sensor de presencia humana](https://dfimg.dfrobot.com/enshop/SEN0609/SEN0609_Main_01.jpg)

- https://www.dfrobot.com/product-2793.html

## Addons con PCB dedicada (UART)

La lógica es la siguiente: cuando el sensor o addon usa un protocolo distinto a UART, se hace un puente con otro microcontrolador (Puya, ATTINY, etc):

```
Sensor/Addon → Microcontrolador puente (Puya, ATTINY, etc) → UART
```

### CAN BUS (SPI)

Permite leer y escribir instrucciones para el protocolo CAN (CAN V2.0B).

![CAN BUS MCP2515](https://m.media-amazon.com/images/I/715HdWhcnvL._AC_SL1342_.jpg)

- https://www.amazon.com/-/es/MCP2515-TJA1050-CAN-compatible-controlador/dp/B0BVH43P9L
- https://www.pacifiko.com/compras-en-linea/wwzmdib-3-pcs-mcp2515-tja1050-can-bus-module-spi-interface-compatible-with-for-arduino-raspberry-pi-esp32-stm-can-bus-controller-receiver

### Expansión con STM32 (F103C8 o F303K8)

Permite expandir las capacidades a otro core basado en STM32 con periféricos más potentes y 32 bits.

**STM32F103C8** (Cortex-M3, 72 MHz) — 9 puertos de comunicación (USART, SPI, I²C, USB, CAN), 7 temporizadores, 2 ADC de 12 bits, DMA de 7 canales y hasta 37 pines GPIO.

![STM32F103C8](https://laelectronica.com.gt/cdn/shop/files/STM32F103C8T6-3.jpg?v=1770083433&width=990)

- https://laelectronica.com.gt/products/board-de-desarrollo-stm32f103c8t6-tipo-c
- https://www.amazon.com/-/es/HiLetgo-STM32F103C8T6-Sistema-Desarrollo-Learning/dp/B07VKSVM21

**STM32F303K8** (Cortex-M4, 72 MHz) — añade FPU y un enfoque analógico avanzado: 1 ADC ultra rápido, 1 DAC, 3 comparadores, 1 amplificador operacional y un temporizador de alta resolución, en un chip de 32 pines (sin USB).

![STM32F303K8](https://tienda.tettsa.gt/wp-content/uploads/2020/04/NUCLEOF303K8-A-A.jpg)

- https://www.digikey.com/en/products/detail/stmicroelectronics/NUCLEO-F303K8/5428805
- https://tienda.tettsa.gt/producto/board-nucleo-stm32f303k8t6/

### Mini expansión con ATTINY85

Core simple de 8 bits y 6 GPIOs.

![ATTINY85](https://tienda.tettsa.gt/wp-content/uploads/2020/06/attiny85.jpg)

- https://tienda.tettsa.gt/producto/microcontrolador-attiny85/
- https://www.amazon.com/-/es/Original-Atmel-ATTINY85-20PU-Tiny85-20Pu-Piezas/dp/B06W9JBJJ6

### Expansión con PY32

ARM Cortex-M0+ de 32 bits con I2C, SPI, UART, ADC de 12 bits, timers de 16 bits y timer de baja potencia.

![PY32](https://www.etstore.in/cdn/shop/files/PY32F002AF15P6TU_81ee0563-1c75-46a0-808e-7389bab30a25.jpg?v=1736690690)

### Módulo RF NRF24L01 2.4GHz (SPI)

Permite transmitir y recibir señales ISM de 2.4 GHz.

![NRF24L01](https://m.media-amazon.com/images/I/51o08KHWqTL._AC_SL1010_.jpg)

- https://www.amazon.com/-/es/HiLetgo-NRF24L01-transceptor-inal%C3%A1mbrico-m%C3%B3dulo/dp/B00WG9HO6Q
- https://laelectronica.com.gt/products/modulo-rf-nrf24l01-24ghz-con-antena

### Jammer de bocinas Bluetooth (SPI)

Permite cortar la señal contaminando con ruido (mismo módulo NRF24L01 de arriba).

![Jammer bocinas Bluetooth](https://laelectronica.com.gt/cdn/shop/files/nrf204l01-pla_e53ab9d3-ba36-4fd3-b7bf-4105b4aaba75.jpg?v=1770068273&width=990)

- https://www.amazon.com/-/es/HiLetgo-NRF24L01-transceptor-inal%C3%A1mbrico-m%C3%B3dulo/dp/B00WG9HO6Q
- https://laelectronica.com.gt/products/modulo-rf-nrf24l01-24ghz-con-antena

### Brújula (I2C)

Magnetómetro de 3 ejes.

![Brujula HMC5883L](https://oxdea.gt/wp-content/uploads/2022/12/HMC5883L-GY-271.png)

- https://oxdea.gt/product/magnetometro-de-3-ejes-hmc5883l-gy-273/
- https://www.amazon.com/-/es/ACEIRMC-QMC5883L-Magnet%C3%B3metro-Potencia-Precisi%C3%B3n/dp/B08T239MLY

### Contador Geiger (Input Capture)

Sensor de radiación ionizante.

![Contador Geiger](https://dfimg.dfrobot.com/enshop/SEN0463/SEN0463_Main_01.jpg)

- https://www.dfrobot.com/product-2547.html

### Sensor de temperatura, humedad y presión atmosférica (SPI/I2C)

Mide temperatura, humedad relativa y presión atmosférica en un solo módulo.

![Sensor temp humedad presion](https://dfimg.dfrobot.com/enshop/image/data/SEN0629/SEN0629_Main_01.jpg)

- https://www.dfrobot.com/product-2918.html

### Sensor de pulso y oxígeno

Mide frecuencia cardiaca y saturación de oxígeno en sangre (SpO2).

![Sensor pulso oxigeno](https://dfimg.dfrobot.com/enshop/SEN0518/SEN0518_Main_01.jpg)

- https://www.dfrobot.com/product-2529.html (UART)
- https://oxdea.gt/product/modulo-sensor-de-frecuencia-cardiaca-y-oximetro-de-pulso-max30102/ (I2C)
- https://tienda.tettsa.gt/producto/pulsioximetro-max30102/ (I2C)
