# Formulario
```html
<!DOCTYPE html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title>Consumo café anual</title>
	<style>
	
	/* Damos formato al formulario */
	form{
		border-radius: 7px; 
		-moz-border-radius: 7px; 
		-webkit-border-radius: 7px; 
		background-color:gray;
		padding:15px;
		}
		
	/* Damos formato a los inputs */	
		
	input{
			margin-right: 15px;
		}
		
	
	
	</style>
	
	<script>
		
		function calcula(){
		//Busca el elemento por la identidad "document.getElementById" y me das el valor que tiene "value"
			var precio= parseFloat(document.getElementById('precio').value);
			var producto = document.getElementById('producto').value;
			var lunes = document.getElementById('lunes').checked;
			var martes = document.getElementById('martes').checked;
			var miercoles = document.getElementById('miercoles').checked;
			var jueves = document.getElementById('jueves').checked;
			var viernes = document.getElementById('viernes').checked;
			var sabado = document.getElementById('sabado').checked;
			var domingo = document.getElementById('domingo').checked;
			alert(" El precio es:  " +precio);
			alert("El producto es:  " + producto);
			
			var total=0;
			
			
			
			if(lunes) {total=total+precio;}
			if(martes) {total=total+precio;}
			if(miercoles) {total=total+precio;}
			if(jueves) {total=total+precio;}
			if(viernes) {total=total+precio;}
			if(sabado) {total=total+precio;}
			if(domingo) {total=total+precio;}
			
			alert("Esta semana te has gastado: " +total);
		}	
		
			
				
	</script>
	
</head>
<body>
	<div>
	<form action=""> <!-- A partir de aquí generamos un formulario -->
		<!-- Generamos dos cajas del formulario-->
	<p>	Producto:	<input type="text" id="producto"> </p>
	<p>	Precio:		<input type="text" id="precio"> </p>

		<br><br>
		<!-- Generamos los checkbox. Los checkbox no son excluyentes, es decir, se puede hacer click en varios de ellos-->
		
		L<input type="checkbox" id="lunes">
		M<input type="checkbox" id="martes">
		X<input type="checkbox" id="miercoles">
		J<input type="checkbox" id="jueves">
		V<input type="checkbox" id="viernes">
		S<input type="checkbox" id="sabado">
		D<input type="checkbox" id="domingo">
		
			<br><br>
		
		Ene<input type="checkbox">
		Feb<input type="checkbox">
		Mar<input type="checkbox">
		Abr<input type="checkbox">
		May<input type="checkbox">
		Jun<input type="checkbox">
		Jul<input type="checkbox">
		Ago<input type="checkbox">
		Sep<input type="checkbox">
		Oct<input type="checkbox">
		Nov<input type="checkbox">
		Dic<input type="checkbox">
		
			<br><br>
		
		Calcular: <input type="submit" onclick="calcula()">
		
		</form>
	
	</div>
	
</body>
</html>
```