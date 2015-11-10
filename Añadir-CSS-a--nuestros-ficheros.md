Añadir Css a nuestros ficheros

**1ª forma**

No debe usarse
```html

<!DOCTYPE html>
<html>
    <head>
       <title>Page Title</title>
    </head>
    <body style="color:#FF0000">
      Hola Mundo
    </body>
</html>
```
**2ª forma**

Se usa en raras ocasiones, cuando nuestra web consta de una sola página
```html
<!DOCTYPE html>
<html>
    <head>
       <title>Page Title</title>
       <style>body {color: red;}</style>
    </head>
    <body>    
     Hola Mundo
    </body>
</html>
```
**3ª forma**

Uso correcto para incrustar CSS
```html
<!DOCTYPE html>
<html>
    <head>
       <title>Page Title</title>
       <link rel="stylesheet" herf="micss.css">
    </head>
    <body>
       Hola Mundo
    </body>
</html>
```