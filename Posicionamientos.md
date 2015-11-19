# Posicionar cajas dentro de otras cajas relative y absolute
```html
<!doctype html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title>Float</title>
	<!--A partir de página 327  -->
	
	<style>
		#container{
			width: 750px;
			height: 500px;
			margin: 15px auto;
			border: 1px solid #000000;
			background-color: #369;
			position:relative;
		
		}	
		
		#primero{
			width: 220px;
			padding: 0 15px;
			background-color: #ccf;
			top: 0;
			left: 0;
			position: absolute;
		}
		
	
		
		#segundo{
			width: 220px;
			padding: 0 15px;
			background-color: #fcc;
			top: 0;
			left: 350px;
			position: absolute;
			z-index:1;
		}
		
			#tercero{
			width: 220px;
			padding: 0 15px;
			background-color: #cff;
			top: 0;
			left: 500px;
			position: absolute;

		}
		
	
	</style>
	
</head>
<body>
	<div id="container">
		<div id="primero">
			<h1 style="position:relative; left:-100px">primero</h1>
			<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Inventore, ducimus, dolorem, velit nesciunt cumque minus ratione assumenda officiis accusantium repellat officia consectetur consequatur hic a rerum beatae explicabo laborum</p>
		</div>
		
		<div id="segundo">
			<h1>segundo</h1>
			<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Doloremque, velit, vitae, accusamus at quis veniam atque optio nisi esse doloribus id architecto commodi explicabo rerum omnis dicta officia distinctio totam!</p>
		</div>
		
		<div id="tercero">
			<h1>tercero</h1>
			<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Optio, eum saepe totam eius nobis doloremque dolorem inventore aliquid quas illo eaque maxime consectetur incidunt animi debitis veritatis expedita fuga dignissimos?</p>
		</div>
		
		
	</div>
</body>
</html>
```