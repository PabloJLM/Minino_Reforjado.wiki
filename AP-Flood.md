# AP Flood

Llena el entorno de redes WiFi falsas (SSIDs inventados), para pruebas de saturación/spam de redes.

## Cómo se usa

1. Entra a la app desde APPS → AP Flood.
2. La pantalla muestra el estado (**ACTIVO** / **IDLE**) y datos del flood en curso.
3. SEL prende o apaga el flood.
4. BACK sale al menú.

## Configurar los nombres de las redes

Los SSIDs se configuran desde **Terminal Avanzada** (Ajustes) con el comando:

```
flood{mensaje1,mensaje2,...}
```

hasta 6 nombres. También se puede ajustar el intervalo del flood:

```
apflood interval <ms>   (0 = lo más rápido)
```

**PC-Mode** también tiene su propio `flood{...}` para lo mismo, por si prefieres cargarlo desde ahí.
