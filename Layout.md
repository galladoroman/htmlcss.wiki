# Layout

```html
<!doctype html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title>Layout</title>
	<style>
	
		body{
			background-color: #fef2f3;
			color: #000000; 
			font-family: "Trebuchet Ms", Arial, "Times New Roman";
			font-size: 1.2em;
		}
		
		#wrapper{
			background-color: #FFFFFF;
			margin: 60px auto;
			width: 900px;
			height: 1024px;
		}
		
		#header{
			background-color: #838283;
			height: 120px;
			width: 900px;
		}
		
		#navigation{
			background-color: #a2a2a2;
			width: 900px;
			height: 20px;
		}
		
		#menu{
			background-color: #333333;
			width: 200px;
			height: 624px;
			float:left;
		}
		
		#content{
			background-color: #d2d0d2;
			width: 900px;
			height: 624px;
		}
		
		#footer{
			background-color: #828382;
			width: 900px;
			height: 180px;
		}
	</style>
</head>
<body>

	<!-- Contenedor principal: start -->
	<div id="wrapper">
		<!-- Cabecera: start -->
		<div id="header">
			cabecera
		</div>
		<!-- Cabecera: end -->
		
		<!-- Navigation: start -->
		<div id="navigation">
			navegación
		</div>
		<!-- Navigation: end -->
		
		<!-- Menu: start -->
		<div id="menu">
			menú
		</div>
		<!-- Menu: end -->
		
		<!-- Content: start -->
		<div id="content">
			contenido
		</div>
		<!-- Content: end -->

		<!-- Footer: start -->
		<div id="footer">
			footer
		</div>
		<!-- Footer: end -->
	</div>
	<!-- Contenedor principal: end -->
</body>
</html>
```