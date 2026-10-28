# Tutorial: GUI de Python para la ALU

> **Nota sobre el nombre:** el proyecto se llamó antes *camioneta* El nombre hace referencia a la forma del layout, parecida a una camioneta de Guatemala. Ahora se llama **Minino Reforjado**; algunas capturas de pantalla en esta wiki todavía muestran el nombre anterior.

Es una interfaz grafica en `tools/visor_alu.py` que maneja la demo de [ALU RISC-V](Tutorial-RISCV) por puerto serial, usando los mismos comandos `alu a/b/op/run` de la [Terminal Avanzada](Ajustes-Terminal-Avanzada). 

Muestra A, B y R como registros de 8 bits junto con las flags, en vez de tener que escribir los comandos a mano.

### Qué necesitas

- Python 3 con `tkinter` (viene incluido por lo general) y la libreria `pyserial`:
    ```
    pip install pyserial
    ```
- El Minino Reforjado conectado por USB.

### Pasos

1. En el Minino Reforjado, entra a **AJUSTES -> Terminal Avz** 
    ![terminal avz](imgs/guialu1.jpeg)

2. Edita la constante `PORT` al inicio de `visor_alu.py` con tu puerto serial (`/dev/ttyACM0` en Linux, `COM3` por ejemplo en Windows).
    [GUI](imgs/guialu2.png)

3. Corre el script:
    ```
    python3 tools/visor_alu.py
    ```
    ![GUI](imgs/guialu3.png)

4. Elegi los operandos **A** y **B**, y la operacion **OP** en el menu desplegable.
    ![GUI](imgs/guialu4.png)

5. Presiona **Play**. La GUI manda los comandos al Minino Reforjado y muestra el resultado en el registro **R**, junto con las flags `Z N OVF C`.
    ![GUI](imgs/guialu5.png)

### Sobre las flags

- **Z** (Zero): se activa cuando el resultado es 0.
- **N** (Negative): solo aplica a `sub` — se activa cuando `A < B`, es decir cuando el resultado real de la resta es negativo. En las demas operaciones siempre es 0.
- **OVF** (Overflow): solo aplica a `add` — se activa cuando `A + B` supera 255 (se sale del rango de 8 bits sin signo). En las demas operaciones siempre es 0.
- **C** (Carry): en `add` es el acarreo de la suma de 8 bits; en `sub` es el "borrow" (se activa si A < B sin signo); en `sll`/`srl` es el ultimo bit que se sale por el corrimiento; en el resto siempre es 0.

### Si no reconoce la respuesta de la ALU

El script valida la respuesta que llega por serial; si no la reconoce, muestra un error con el texto crudo recibido en vez de crashear. La causa mas comun es que el dispositivo no estaba parado en **Ajustes -> Terminal Avz** cuando se presiono Play.
