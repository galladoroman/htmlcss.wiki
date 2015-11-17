Estructura básica HTML
```html

<!doctype html>
<html>
<head>
   <meta charset="UTF-8">
<title>Título de la página</title>
</head>
<body>

</body>
</html>

<b>…</b> Poner texto en negrita Puede ser sustituido por CSS.

<strong>…</strong> Poner texto en negrita Puede ser sustituido por CSS.

<i>…</i> Poner texto en cursiva Puede ser sustituido por CSS.

<em>…</em> Poner texto en cursiva Puede ser sustituido por CSS.

<u>…</u> Poner texto subrayado Deprecated. Sustituir por CSS.

<small>…</small> Poner texto más pequeño Puede ser sustituido por CSS.

<big>…</big> Poner texto más grande Puede ser sustituido por CSS.

<sub>…</sub> Poner texto subíndice Puede ser sustituido por CSS.

<sup>…</sup> Poner texto superíndice Puede ser sustituido por CSS.

<strike>…</strike> Poner texto como tachado Deprecated. Sustituir por CSS.

<s>…</s> Poner texto como tachado Deprecated. Sustituir por CSS.

<del>…</del> Poner texto como tachado Puede ser sustituido por CSS. 

src
Este atributo es obligatorio e indica el nombre del archivo de imagen (entre comillas) o la URL desde la que se va a obtener la imagen.Obligatorio. Si no se incluye no se mostrará imagen alguna.

align
Permite controlar la alineación de una imagen con respecto a una línea de texto adyacente o a otras imágenes en esa línea. Los valores posibles son los ya conocidos left, right, middle, top, bottom.
Atributo obsoleto (deprecated). Sustituir por CSS.

alt
Entre comillas podremos escribir un texto que se mostrará si la imagen no llega a cargar, mientras se carga o, cuando visualizando ya la imagen, pasamos el ratón por encima.
Atributo requerido, se recomienda incluirlo aunque si no se hace la imagen se mostrará.

width
Este atributo es opcional pero podemos ponerlo para especificar al navegador que muestre la imagen con un tamaño específico. Significa “ancho de la imagen” que vamos a representar. Si no se escribe, se carga la imagen con el tamaño original.
Opcional. Indicar valor en pixeles. También se puede indicar con CSS.

height
Al igual que el atributo width, es opcional. Este atributo indica el alto de la imagen.
Opcional. Indicar valor en pixeles. También se puede indicar con CSS.

border
Con border especificamos el ancho del borde que rodea la imagen. Si se indica 0 equivale a “sin borde”.
Atributo obsoleto (deprecated). Sustituir por CSS.
```