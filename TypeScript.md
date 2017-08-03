Utilizado en proyectos Grandes. Este lenguge se precompila en un js, el cual es referenciado en la pagina HTML que lo ocupe. Type Script es Java Script que quiere decir type Script Soporta cualquier instruccion de JavaScript.

### Requisitos

1. Descargar el paquete de TypeScript para **Visual Studio 2015** desde el siguiente link: https://www.microsoft.com/en-us/download/details.aspx?id=48593

### Configuracion

**VisualStudio:** La configuracion se la realiza a travez de las **propiedades del proyecto**. 
**VisualStudioCode:** Creacion archivo tsconfig.json.

### Clases

    class person {
        //Constructor
        constructor(firstName:string, lastName: string) {
            this.fullName = firstName + ' ' + lastName;
        };
        //Atributos. Los atributos se inicializan sin ningun decorador inicial
        firtsName: string;
        lastName: string;
        fullName: string;
    }


### Bibliografía

**Documentacion TypeScript(tsconfig.json):** http://www.typescriptlang.org/docs/handbook/tsconfig-json.html