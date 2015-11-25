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
	
	h1{
		text-align: center;
	}	
	
	
	</style>
	
	<script>
		
		function calcula(){
		//Busca el elemento por la identidad "document.getElementById" y me das el valor que tiene "value"
		//Con ParseFloat le damos valores decimales al número
			var precio= parseFloat(document.getElementById('precio').value);
			var producto = document.getElementById('producto').value;
			var lunes = document.getElementById('lunes').checked;
			var martes = document.getElementById('martes').checked;
			var miercoles = document.getElementById('miercoles').checked;
			var jueves = document.getElementById('jueves').checked;
			var viernes = document.getElementById('viernes').checked;
			var sabado = document.getElementById('sabado').checked;
			var domingo = document.getElementById('domingo').checked;
			var enero =document.getElementById('enero').checked;
			var febrero =document.getElementById('febrero').checked;
			var marzo =document.getElementById('marzo').checked;
			var abril =document.getElementById('abril').checked;
			var mayo =document.getElementById('mayo').checked;
			var junio =document.getElementById('junio').checked;
			var julio =document.getElementById('julio').checked;
			var agosto =document.getElementById('agosto').checked;
			var septiembre =document.getElementById('septiembre').checked;
			var octubre =document.getElementById('octubre').checked;
			var noviembre =document.getElementById('noviembre').checked;
			var diciembre =document.getElementById('diciembre').checked;
			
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
			
			// toFixed(2) indica que el número será de 2 decimales
			alert("Esta semana te has gastado: " +total.toFixed(2));
		
			var semanas=4;
			var subtotal=0;
			
			if(enero) {subtotal= semanas*total;}
			alert(subtotal);
			if(febrero) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(marzo) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(abril) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(mayo) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(junio) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(julio) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(agosto) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(septiembre) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(octubre) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(noviembre) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			if(diciembre) {subtotal = subtotal + (semanas*total);}
			alert(subtotal);
			
			
			
			alert("Este año te has gastado:  " + (subtotal));

				document.getElementById("resultado").innerHTML = subtotal;
			
		}	
		
		
			
			
				
	</script>
	
</head>
<body>
				<h1 id="resultado" type="text"></h1>
	<div>
	<form action="" onsubmit="return false"> <!-- A partir de aquí generamos un formulario -->
		<!-- Generamos dos cajas del formulario-->
	<p>		<input type="text" id="producto">Producto </p>
	<p>		<input type="text" id="precio">Precio </p>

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
		
		Ene<input type="checkbox" id="enero">
		Feb<input type="checkbox" id="febrero">
		Mar<input type="checkbox" id="marzo">
		Abr<input type="checkbox" id="abril">
		May<input type="checkbox" id="mayo">
		Jun<input type="checkbox" id="junio">
		Jul<input type="checkbox" id="julio">
		Ago<input type="checkbox" id="agosto">
		Sep<input type="checkbox" id="septiembre">
		Oct<input type="checkbox" id="octubre">
		Nov<input type="checkbox" id="noviembre">
		Dic<input type="checkbox" id="diciembre">
		
			<br><br>
		
		Calcular: <input type="submit" onclick="calcula()">
		
		</form>
	
	</div>
	
</body>
</html>
```