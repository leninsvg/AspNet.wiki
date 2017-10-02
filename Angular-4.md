## Angular 4 (Configuracion Visual Studio)

### Requisitos (versiones actuales)

1. Instalacion Node: https://nodejs.org/es/
1. **Instalacion o Actualizacion** NPM - incluido en Node en caso de tener instalado npm y node el siguiente link muestra como **actualizar npm**: https://stackoverflow.com/questions/18412129/how-do-i-update-node-and-npm-on-windows
1. Instalacion type Script para visual studio: https://www.microsoft.com/en-us/download/details.aspx?id=48593

### Instalacion

1. Crear un proyecto web en Visual Studio
1. Descargar el proyecto **quickstart** del siguiente link: https://github.com/angular/quickstart
1. Copiar **src, bs-config.json, package.json, tslint.json** en el Proyecto de visual Estudio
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

**Recuperar Paquetes:** Click derecho en package.json y seleccionar Recuperar paqueteds

**Reiniciar el Visual Studio**

## Routing

### Configuracion VisualStudio

Para habilitar el routing en visual studio editar la seccion del **WebConfig** el tag **<system.webServer></system.webServer>**

	<system.webServer>
	<rewrite>
	  <rules>
		<rule name="Angular Routes" stopProcessing="true">
		  <match url=".*" />
		  <conditions logicalGrouping="MatchAll">
			<add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
			<add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
		  </conditions>
		  <action type="Rewrite" url="/src/" />
		</rule>
	  </rules>
	</rewrite>
	<validation validateIntegratedModeConfiguration="false"/>
	<modules>
	  <remove name="ApplicationInsightsWebTracking"/>
	  <add name="ApplicationInsightsWebTracking" type="Microsoft.ApplicationInsights.Web.ApplicationInsightsHttpModule, Microsoft.AI.Web"
		preCondition="managedHandler"/>
	</modules>
	</system.webServer>

### AuthGuard

# Bibliografia

**Angular 4 en Visusal Studio:**  https://www.youtube.com/watch?v=WWQZCDegWHg&list=PL6n9fhu94yhWqGD8BuKuX-VTKqlNBj-m6 

**Configuracion Angular 2,4 en visual studio:** https://angular.io/guide/visual-studio-2015#!#build-and-run

**Instalacion Angular 4:** http://victorroblesweb.es/2017/03/28/instalar-angular-4-paso-paso/

**Rutes Angular4:** https://angular.io/api/router/Routes

**Angular 2 Confirm:** https://github.com/craftpip/angular-confirm

**Todo Sobre Rutas Angular4:** https://angular.io/guide/router
