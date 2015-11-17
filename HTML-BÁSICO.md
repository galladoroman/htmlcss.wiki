#Inicio
* [títulos] (https://github.com/galladoroman/htmlcss/wiki/HTML-B%C3%81SICO)
* [párrafos](https://github.com/galladoroman/htmlcss/wiki/HTML-B%C3%81SICO#p%C3%A1rrafos)  

#Títulos

```html
<!DOCTYPE html>
<html>
<head>
    <title>My first web page</title>
</head>
<body>
    This is my first web page
</body>
</html>
```
[volver](https://github.com/galladoroman/htmlcss/wiki/HTML-B%C3%81SICO#inicio)  


#Párrafos
```html
<!DOCTYPE html>
<html>
<head>
    <title>My first web page</title>
</head>
<body>
    This is my first web page
    How exciting
    <p>This is my first web page</p>
    <p>How exciting</p>
    <p>Yes, that really <em>is</em> exciting. <strong>Warning:</strong> level of excitement may cause head to explode.</p>
    This is my first web page<br>
How exciting
</body>
</html>
```
[volver](https://github.com/galladoroman/htmlcss/wiki/HTML-B%C3%81SICO#inicio)  


#Listas

Hay dos tipos de listas ol y ul. Las ol son listas ordenadas ( y coloca números) y la ul desordenadas ( y coloca puntos).
```html
<ol>
    <li>  primero    </li>
    <li>  segundo    </li>
</ol>

<ul>
    <li>  primero    </li>
    <li>  segundo    </li>
</ul>
```

# Enlaces

La etiqueta es "a" que lleva un atributo "href" que apunta a la página que queremos mostrar.

Ejemplo:

```html
<a href="www.google.es"> Google </a>

```

# Imágenes

La etiqueta se abre y se cierra al instante. "Alt" es para invidentes. Width y height son el ancho y el alto de la foto.

```html

<img src="http://ruta de imagen" alt= " " width="" height=""/>

```

# Tablas

```html
<table>
     <tr>
          <td>..........</td>
          <td>..........</td>
          <td>..........</td>
     </tr>
</table>
```

# Formularios

```html
<form>
     	Nombre<input type="text">
        Apellido<input type="text">
        Contraseña<input type="password">
	Recibir noticias<input type="checkbox" checked>
        Recibir (radio)<input type="radio">
        Escribir texto <textarea name="" id="" cols="30" rows="10"></textarea>
	       
        <select>
		<option>opción 1</option>
		<option>opción 2</option>
		<option>opción 3</option>
	</select>
       <input type="submit" value="Enviar">
</form>
```





</form>