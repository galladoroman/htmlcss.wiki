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
			height: 300px;
			/*margin: 15px auto;*/
		
			
		}
	

	
	table{
		width: 400px;
		height: 300px;
		background-color:#9ED2EA;
		border-spacing:16px;
		margin:3px;
	
	
		}
		
		
		#1{
			float:left;
		}
	
		#2{
			float:left;
		}
	td{
		
		border-radius: 20px 20px 20px 20px;
		-moz-border-radius: 20px 20px 20px 20px;
		-webkit-border-radius: 20px 20px 20px 20px;
		font-weight:bold;
		background-color:#FFFFFB;
		text-align: center;
		-moz-box-shadow: 10px 10px 5px #888;
		-webkit-box-shadow: 10px 10px 5px #888;
		box-shadow: 2px 10px 5px #888;
		font-size:2em;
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
</head>
<body>

		<div id="container">
		
			
			<table id="1">
				<tr>
					<td  class="colorrojo">C</td>
					<td colspan="3" class="colorgris"></td>
					
				</tr>
				<tr>
					<td>7</td>
					<td>8</td>
					<td>9</td>
					<td class="colorcrema">+</td>
				</tr>
				<tr>
					<td>4</td>
					<td>5</td>
					<td>6</td>
					<td  class="colorcrema">-</td>
				</tr>
				<tr>
					<td>1</td>
					<td>2</td>
					<td>3</td>
					<td  class="colorcrema">/</td>
				</tr>
				<tr>
					<td>0</td>
					<td>.</td>
					<td  class="colorigual">=</td>
					<td  class="colorcrema">x</td>
				</tr>
				
				
				
			</table>
			
			
			<table id="2">
				<tr>
					<td  class="colorrojo">C</td>
					<td colspan="3" class="colorgris"></td>
					
				</tr>
				<tr>
					<td>7</td>
					<td>8</td>
					<td>9</td>
					<td class="colorcrema">+</td>
				</tr>
				<tr>
					<td>4</td>
					<td>5</td>
					<td>6</td>
					<td  class="colorcrema">-</td>
				</tr>
				<tr>
					<td>1</td>
					<td>2</td>
					<td>3</td>
					<td  class="colorcrema">/</td>
				</tr>
				<tr>
					<td>0</td>
					<td>.</td>
					<td  class="colorigual">=</td>
					<td  class="colorcrema">x</td>
				</tr>
				
				
				
			</table>
	</div>
</body>
</html>

```