#Calculadora 
```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Calculadora</title>
	<style>
	#container{
			width: 400px;
			height: 440px;
			margin: 15px auto;
			border: 1px solid #000000;
			
		}
	

	
	table{
		width: 400px;
		height: 300px;
		background-color:#9ED2EA;
		border-spacing:16px;
	
		
	}
	
	td{
		
		border:2px solid #9ED2EA;
		border-width: 10px; 
		border-radius: 20px 20px 20px 20px;
		-moz-border-radius: 20px 20px 20px 20px;
		-webkit-border-radius: 20px 20px 20px 20px;
		font-weight:bold;
		background-color:#FFFFFB;
		text-align: center;
		-moz-box-shadow: 10px 10px 5px #888;
		-webkit-box-shadow: 10px 10px 5px #888;
		box-shadow: 2px 10px 5px #888;
			}

	.colorrojo{
		background-color:#FC7E81;
	}	
	
	.colorgris{
		background-color: #7FA8BC;
		border: 5px inset;
		
	}
	
	.colorcrema{
		background-color: #FFDAB9;
	}
	
	.colorigual{
		background-color:#F1FF92;
		
	}
	
	#cabecera{
		text-align:center;
	}
	
	</style>
	

	<script>
	
		var operacion="";
	
		function envia(digito){
		operacion = operacion+digito;	
		document.getElementById("pantalla").innerHTML = operacion;	
		
		}
		
		function calcular(){
			document.getElementById("pantalla").innerHTML =eval(operacion);
		}
		
		function borrar(){
			//La propiedad slice borra los elementos que desees.Ejemplo (0,-1) Borra el último elemento añadido
			operacion = operacion.slice(0,-1);
			document.getElementById("pantalla").innerHTML = operacion;
			
		}
	</script>
	
	
</head>
<body>

		<div id="container">
		
			
			<table>
				<tr>
					<td  class="colorrojo" onclick="borrar()">C</td>
					<td colspan="3" class="colorgris" id="pantalla"></td>
					
				</tr>
				<tr>
					<td onclick="envia(7)">7</td>
					<td onclick="envia(8)">8</td>
					<td onclick="envia(9)">9</td>
					<td class="colorcrema" onclick="envia('+')">+</td>
				</tr>
				<tr>
					<td onclick="envia(4)">4</td>
					<td onclick="envia(5)">5</td>
					<td onclick="envia(6)">6</td>
					<td  class="colorcrema" onclick="envia('-')">-</td>
				</tr>
				<tr>
					<td onclick="envia(1)">1</td>
					<td onclick="envia(2)">2</td>
					<td onclick="envia(3)">3</td>
					<td  class="colorcrema" onclick="envia('/')">/</td>
				</tr>
				<tr>
					<td onclick="envia(0)">0</td>
					<td onclick="envia('.')">.</td>
					<td  class="colorigual" onclick="calcular()">=</td>
					<td  class="colorcrema" onclick="envia('*')">x</td>
				</tr>
				<tr>
					<td class="colorcrema" onclick="envia('(')">(</td>
					<td class="colorcrema" onclick="envia(')')">)</td>
					<td class="colorcrema" onclick="envia('')"></td>
					<td class="colorcrema" onclick="envia('')"></td>
				</tr>
				
				
				
			</table>
	</div>
</body>
</html>
```