# SD Storage

Administrador de archivos de la SD **por WiFi** 

Se puede acceder con cualquier navegador desde una PC o celular

## Cómo se usa

1. Entra desde AJUSTES -> SD Storage.
![Pantalla ajustes](imgs/sd1.jpeg)
2. Inicia el servidor
![Pantalla ajustes](imgs/sd2.jpeg)
3. Desde una PC o celular, conéctate a esa red WiFi y entra a la IP mostrada para administrar los archivos.
    - Desde un celular
    ![celular](imgs/sd3.jpeg)
    ![celular](imgs/sd4.jpeg)

    - Desde una PC
    ![pc](imgs/sd5.png)

5. BACK detiene el servidor (si está activo) y sale al menú.

## Cómo personalizar el HTML del servidor

Se puede personalizar la forma y estetica del servidor para la SD, subiendo un html y un css con la forma deseada
### Estructura mínima del HTML

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mi SD</title>
  <link rel="stylesheet" href="/style.css">   <!-- obligatorio -->
</head>
<body>
  <h1>Título</h1>
  <div id="crumbs"></div>                      <!-- ruta actual -->
  <table><tbody id="rows"></tbody></table>     <!-- lista de archivos -->
  <input type="file" id="file">                <!-- subir archivo -->
  <button onclick="doUpload()">Subir</button>
  <div id="status"></div>                      <!-- mensajes -->
  <script> /* copiar el JS del index.html de ejemplo */ </script>
</body>
</html>
```

### Plantilla de colores del CSS

```css
:root{
  --bg:#58177a;      /* fondo */
  --title:#fbbe0f;   /* título y acentos */
  --panel:#43105d;   /* tablas y tarjetas */
  --edge:#7b2fa6;    /* bordes */
  --fg:#f5ecfb;      /* texto */
}
body{background:var(--bg);color:var(--fg)}
h1{color:var(--title)}
```
## Ejemplo de personalizacion

En este ejemplo se subira un html y css para cambiar los colores del servidor
![pc](imgs/sd6.png)
![pc](imgs/sd7.png)
![pc](imgs/sd8.png)

Luego subimos los archivos, veremos que debajo dira: **Listo, recarga la pagina para verlo**
![pc](imgs/sd9.png)

Recargamos la pagina y veremos que los cambios se aplicaron y asimismo se quedaron escritos en la memoria del microcontrolador 
![pc](imgs/sd10.png)
![pc](imgs/sd11.jpeg)
