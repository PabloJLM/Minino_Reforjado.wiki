# Wifi Captive Portal

Crea una red WiFi con un portal cautivo, para pruebas de ingeniería social: cualquiera que se conecte ve una página que le pide credenciales (o lo que tenga el portal, ya que el html y css es editable por SD), y queda registrado en un log.

## Cómo se usa

1. Entra a la app desde APPS → Wifi Captive Portal.
2. Si está **INACTIVO**, la pantalla muestra la carpeta de la SD que usa (`/portal/`) y el archivo de log (`captive_log.txt`).
3. SEL inicia el portal. Al quedar **ACTIVO** se muestra el SSID del AP y la IP para conectarse.
4. BACK detiene el portal (si está activo) y sale al menú.

## Contenido del portal

- El HTML/CSS del portal puede cargarse desde la SD (carpeta `/portal/`), con tu propio diseño.
- Si no hay nada en la SD, usa un portal por defecto que ya trae el firmware.

## Revisar capturas

El log (`captive_log.txt`) se puede revisar desde **PC-Mode** (comandos `logcap`, `logfull`, `logclear`, `logstats`) o directamente en la SD.
