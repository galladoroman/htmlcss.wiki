# Formulario con email y calendario y barra de desplazamiento

```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Document</title>
	
	<style>
		[required]{
			border-color:green;
			box-shadow: 0px 0px 5px green;
		}

	:invalid{
		border-color:red;
		box-shadow: 0px 0px 5px red;
	}
	</style>
	
</head>
<body>
	<table>
		<tr>
			<td>Nombre</td>	
			<td><input type="text" required></td>
		</tr>
		<tr>
			<td>Apellidos</td>	
			<td><input type="text" required></td>
		</tr>
		<tr>
			<td>Email</td>
			<td><input type="email" placeholder="info@emial.com"></td>
		</tr>
		<tr>
			<td>Fecha</td>
			<td><input type="date" value="2016-02-15"></td>
		</tr>
		<tr>
			<td>Encuesta</td>
			<td><input type="range" max="10" min="1" value="5"></td>
		</tr>
	</table>
	
</body>
</html>
```