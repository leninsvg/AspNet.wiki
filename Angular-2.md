### Angular 2 en Visual Studio

#### Requisitos (versiones actuales)

1. Instalacion Node: https://nodejs.org/es/
1. **Instalacion o Actualizacion** NPM - incluido en Node en caso de tener instalado npm y node el siguiente link muestra como **actualizar npm**: https://stackoverflow.com/questions/18412129/how-do-i-update-node-and-npm-on-windows
1. Instalacion type Script para visual studio: https://www.microsoft.com/en-us/download/details.aspx?id=48593

#### Instalacion

1. Crear un proyecto web en Visual Studio
1. Descargar el proyecto **quickstart** del siguiente link: https://github.com/angular/quickstart
1. Copiar **src, bs-config.json, package.json, tslint.json** en el Proyecto de visual Estudio
1. Modificar los siguientes archivos. Modificar las lineas respectivas dejándolas del siguiente modo:

**index.html**

	<base href="/src/">

	<script src="/node_modules/core-js/client/shim.min.js"></script>
	<script src="/node_modules/zone.js/dist/zone.js"></script>
	<script src="/node_modules/systemjs/dist/system.src.js"></script>

**system.config.js**

	'npm:': '/node_modules/'

**tsconfig.json adicion linea**

	"compileOnSave" : true

**Reiniciar el Visual Studio**

### Bibliografia

**Angular 2 en Visual Studio:** https://www.youtube.com/watch?v=WWQZCDegWHg&list=PL6n9fhu94yhWqGD8BuKuX-VTKqlNBj-m6 

**Servicion Rest(Observables):** http://academia-binaria.com/comunicaciones-http-observables-con-angular2/

**Routing:** http://academia-binaria.com/enrutado-con-angular2-el-nuevo-spa/
 
