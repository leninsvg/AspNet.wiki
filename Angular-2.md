### Angular 2 en Visual Studio

1. Crear un proyecto web en Visual Studio
1. Descargar el proyecto **quickstart** del siguiente link: https://github.com/angular/quickstart
1. Copiar **src, bs-config.json, package.json, tslint.json** en el Proyecto de visual Estudio
1. En el archivo index.html ubicado en la carpta src. Dejarlo del siguiente modo:

**index.html**

	<!DOCTYPE html>
	<html>
	  <head>
		<title>Angular QuickStart</title>
		<base href="/src/">
		<meta charset="UTF-8">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<link rel="stylesheet" href="styles.css">
		<!-- Polyfill(s) for older browsers -->
		<script src="/node_modules/core-js/client/shim.min.js"></script>
		<script src="/node_modules/zone.js/dist/zone.js"></script>
		<script src="/node_modules/systemjs/dist/system.src.js"></script>
		<script src="systemjs.config.js"></script>
		<script>
		  System.import('main.js').catch(function(err){ console.error(err); });
		</script>
	  </head>
	  <body>
		<my-app>Loading AppComponent content here ...</my-app>
	  </body>
	</html>

### Bibliografia

**Angular 2 en Visual Studio:** https://www.youtube.com/watch?v=WWQZCDegWHg&list=PL6n9fhu94yhWqGD8BuKuX-VTKqlNBj-m6 

**Servicion Rest(Observables):** http://academia-binaria.com/comunicaciones-http-observables-con-angular2/

**Routing:** http://academia-binaria.com/enrutado-con-angular2-el-nuevo-spa/
 
