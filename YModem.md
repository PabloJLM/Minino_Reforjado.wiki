# YModem

Transfiere archivos entre la SD y una PC usando el protocolo YMODEM real (no un toolkit, implementación propia del protocolo).

## Cómo se usa

1. Entra a la app desde APPS → YModem.
2. Conecta la camioneta a la PC por cable.
3. La pantalla muestra una lista: arriba `[ Recibir archivo ]`, y debajo los archivos de la raíz de la SD.
   - UP/DOWN mueve la selección.
   - BACK regresa al menú.
4. **Para enviar un archivo de la SD a la PC:** selecciona el archivo (no la opción de recibir) y dale SEL. La pantalla muestra "Enviando por YMODEM..." — del lado de la PC hay que iniciar la recepción justo en ese momento.
5. **Para recibir un archivo de la PC:** selecciona `[ Recibir archivo ]` y dale SEL. La pantalla muestra "Esperando envío..." — del lado de la PC hay que iniciar el envío.
6. Al terminar (bien o con error) se muestra un mensaje de estado; SEL o BACK regresan a la lista.

## Del lado de la PC

Se probó con **CoolTerm** (Connection → Receive Ymodem... / Send Ymodem...). Es lento y solo se confirmó funcionando bien con esa herramienta — otras (CuteCom, PuTTY) tuvieron problemas o no soportan YMODEM.
