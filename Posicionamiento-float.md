#Posicionamiento float 

```html
<!doctype html>
<html lang="es">
<head>
	<meta charset="UTF-8">
	<title>Float</title>
	<style>
		.floatleft{
			float:left;
			margin:15px;
		}
		
		.fija{
			position: fixed;
			bottom: 0px;
			left: 50px;
		}
	</style>
</head>
<body>
	<div id="container">
		<img class="fija" <style="clear:both"  width="100px" src="data:image/png;base64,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" alt="">
		<img class="floatleft" src="https://i-ssl.ligatus.com/dmu/is/17/1/2/5/7/6/4/356_356x200_A114.jpg" width="200px">
	
		<h1>Primero</h1>
		<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Illum, at, saepe, magnam, ut earum illo repellat alias itaque maiores fugiat provident nesciunt modi aperiam doloremque dolores deleniti dolorem. Suscipit, maiores.</p>
		<h1 style="clear:both">Segundo</h1>
		<p style="clear:both">Lorem ipsum dolor sit amet, consectetur adipisicing elit. Voluptatibus, animi, quia, fugiat harum fugit esse consequuntur nesciunt voluptates a consequatur nemo porro sint assumenda repudiandae error enim nihil eveniet dicta.</p>
		<h1>Tercero</h1>
		<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. A officiis quae ea architecto voluptatibus qui quo quia nisi dignissimos. Obcaecati ut doloribus fuga accusantium totam harum illo consectetur dolore fugit?</p>
	</div>
</body>
</html>
```