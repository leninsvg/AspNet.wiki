## Validaciones

### Requisitos

1. AngularJS.Messages

### Importaciones

	var app = angular.module('app', [
		'ngMessages'
	]);

**Formulario de validación**

Para realizar las validacioens se necesita un formulario. Para en caso de no tener uno angular nos permite utilizar **ng-form** del siguiente modo.

	<div ng-form="frmReferido" class="form-horizontal" novalidate>
	</div>

Una vez que se tiene el formulario la validacion tendra un formato similar al siguiente. Una validacion trabaja con el **name** del elemento html

#### Templates

El uso de los templates es para **anidar todas las validaciones de un formulario** en un sitio centralizado. En este caso se utiliza un Script en el cual almacenamos nuestras validaciones. Para hacaer uso de un template se lo hace en funcion del **id**. Que en el ejemple es **id="error-messages"**

	<script type="text/ng-template" id="error-messages">
		<p ng-message="minlength">3 caracteres mínimo.</p>
		<p ng-message="maxlength">Excedió el número de caracteres permitidos.</p>
		<p ng-message="required">Campo Requerido.</p>
		<p ng-message="email">Email no valido.</p>
		<p ng-message="number">Campo numérico</p>
	</script>

A continuacion la siguiente linea se utiliza para llamar al template

        <div ng-messages-include="error-messages"></div>

**Ejemplo**

	<div ng-class="{'has-error' : frmReferido.Identificacion.$touched && frmReferido.Identificacion.$invalid }" class="col-xs-8">
		<input type="text" class="form-control" ng-model="persona.Identificacion" ng-blur="VerificarIdentificacion(persona.Identificacion);"
			   ng-disabled="persona.EstadoIdentificacion"
			   name="Identificacion"
			   ng-minlength="minlengthIdentificacion"
			   ng-maxlength="64"
			   ng-pattern="patternIdentificacion"
			   required>
		<div class="help-block" ng-messages="frmReferido.Identificacion.$error" ng-if="frmReferido.Identificacion.$dirty || (persona.Identificacion.length>0 ? frmReferido.Identificacion.$pristine:frmReferido.Identificacion.$touched)" style="color:#a94442">
			<p ng-message="minlength">Ingrese {{minlengthIdentificacion}} caracteres.</p>
			<div ng-messages-include="error-messages"></div>                                    
			<p ng-message="pattern">{{ patternMensaje }}</p>
		</div>
	</div>

### Resetear la validacion de un formulario a su estado inicial

	//Resetea las validaciones del formulario
	$scope.frmReferido; //hace referencia al formulario 
    $scope.reset = function (form) {
        form.$setPristine();
        form.$setUntouched();
    };
	$scope.reset($scope.frmReferido);

### Bibliografía

**Ducumentación Validacion:** https://docs.angularjs.org/guide/forms 

### Bibliografía General

Welcome to the Project-Angular-.Net wiki!

Content-type: application/json; charset=utf-8

**Customisar NavBar**
http://work.smarchal.com/twbscolor/css/1972b8b5bed9ecf0f1fbffbb1

**Date TimePicker**
https://github.com/atais/angular-eonasdan-datetimepicker

**Select**
Nuget ui-select  https://github.com/angular-ui/ui-select/tree/v0.19.5

**Select(Temas)**

https://github.com/angular-ui/ui-select/wiki/ui-select

**Validaciones**
http://plnkr.co/edit/ZAaObu?p=preview

**PopPup, Dialogos y Modales**
https://github.com/likeastore/ngDialog

**Tiempo**
https://github.com/urish/angular-moment

**Agular WebServices - Soap**
https://github.com/andrewmcgivery/angular-soap

**Coneccion Postgrest**
https://marketplace.visualstudio.com/items?itemName=RojanskyS.NpgsqlPostgreSQLIntegration

**Get Parameters from URL y Varios**
https://docs.angularjs.org/api/ng/service/$location

**block loading**
https://github.com/McNull/angular-block-ui
http://angular-block-ui.nullest.com/#!/examples/manual-blocking-examples

**AutoMapper C#**
https://dotnetcademy.net/Learn/2/Pages/2

** Serializacion y Referencia circular**
https://forums.asp.net/t/2057281.aspx?The+ObjectContent+1+type+failed+to+serialize+the+response+body+for+content+type+application+json+charset+utf+8+

           //Evito las referencias circulares al trabajar con Entity FrameWork         
            //config.Formatters.JsonFormatter.SerializerSettings.ReferenceLoopHandling = 
           Newtonsoft.Json.ReferenceLoopHandling.Serialize;
            //config.Formatters.JsonFormatter.SerializerSettings.PreserveReferencesHandling = 
            Newtonsoft.Json.PreserveReferencesHandling.Objects;
            //Serializacion
            var json = config.Formatters.JsonFormatter;
            json.SerializerSettings.PreserveReferencesHandling = Newtonsoft.Json.PreserveReferencesHandling.Objects;
            config.Formatters.Remove(config.Formatters.XmlFormatter);

**Nota:** importar al final el ccss para obtener resultados

**Instanciar objeto sin bindig AngularJS**
https://docs.angularjs.org/api/ng/function/angular.copy

**Oracle.Data.Access 64bits** https://www.nuget.org/packages/odp.net.x64/

**Angular $Http pasar valores sin modificar** `encodeURIComponent(data)`

**Angular Mensages Flotantes toaster:** https://github.com/Foxandxss/angular-toastr

**String a Number en la Vista (Angular):** https://docs.angularjs.org/error/ngModel/numfmt

**Asp.Net Token:** http://www.c-sharpcorner.com/UploadFile/ff2f08/token-based-authentication-using-Asp-Net-web-api-owin-and-i/ https://www.codeproject.com/Articles/1183150/Securing-ASP-NET-Web-API-using-Custom-Token-Based

**Tabla Angular js:** http://ng-table.com/#/pagination/demo-api

**Auditoria:** http://www.c-sharpcorner.com/UploadFile/36985e/implementing-audit-trails-using-Asp-Net-mvc-actionfilters/

**Audit Trial:** https://www.codeproject.com/Articles/34233/Implementing-Audit-history-tracking-using-Prototyp

https://www.codeproject.com/Articles/1019511/Audit-trail-and-data-versioning-with-Csharp-and-MV

**Link Angular2:** https://www.codeproject.com/Articles/1181888/Angular-in-ASP-NET-MVC-Web-API-Part 