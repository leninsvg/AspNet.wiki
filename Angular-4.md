### Angular 4 (Configuracion Visual Studio)

#### Requisitos (versiones actuales)

1. Instalacion Node: https://nodejs.org/es/
1. **Instalacion o Actualizacion** NPM - incluido en Node en caso de tener instalado npm y node el siguiente link muestra como **actualizar npm**: https://stackoverflow.com/questions/18412129/how-do-i-update-node-and-npm-on-windows
1. Instalacion type Script para visual studio: https://www.microsoft.com/en-us/download/details.aspx?id=48593

#### Instalacion

1. Crear un proyecto web en Visual Studio
1. Descargar el proyecto tutorial del angular 4 desde su pagina oficial: https://angular.io/generated/zips/toh-pt2/toh-pt2.zip
1. Copiar **src, bs-config.json, e2e-spec.ts, package.json, tslint.json** en el Proyecto de visual Estudio.
1. Incluir los archivos copiados en Visual Studio.

![IncluirArchivos](https://user-images.githubusercontent.com/13632034/29537550-c232f596-8687-11e7-9de6-9e6ad3e8f7ce.PNG)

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

**Recuperar Paquetes:** Click derecho en packages.json y seleccionar Recuperar paqueteds

**Reiniciar el Visual Studio**

### Bibliografia

**Angular 2 en Visual Studio:** https://www.youtube.com/watch?v=WWQZCDegWHg&list=PL6n9fhu94yhWqGD8BuKuX-VTKqlNBj-m6 


# Bibliografia

**Angular 4 en Visusal Studio:** https://www.youtube.com/watch?v=HB6ftmxKzL8&list=PLWLZ_apLEW9DYd-7zct0P9Sia7nx--kN3

 https://www.codeproject.com/Articles/1193423/Integrating-the-Angular-CLI-With-Visual-Studio