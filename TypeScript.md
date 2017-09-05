# Temario


Utilizado en proyectos Grandes. Este lenguge se precompila en un js, el cual es referenciado en la pagina HTML que lo ocupe. Type Script es Java Script que quiere decir type Script Soporta cualquier instruccion de JavaScript.

### Requisitos

1. Descargar el paquete de TypeScript para **Visual Studio 2015** desde el siguiente link: https://www.microsoft.com/en-us/download/details.aspx?id=48593

### Configuracion

**VisualStudio:** La configuracion se la realiza a travez de las **propiedades del proyecto**. 
**VisualStudioCode:** Creacion archivo tsconfig.json.

### Clases

Las clases en TypeScritp son utilizadas del siguiente modo. Una clase puede ser utilizada en otro lado. Archivo **person.ts**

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

**Instanciar Clases:** Para instanciar una clase se lo hace desde cualquier lado. Ademas se puede tener acceso a la clase a travez de cualquier lugar. Basta con que se la haya imortado antes del sitio a ser usado. Archivo **app.ts**

    var auxPerson = new person('Lenin', 'Samaniego');

### Declaracion de Variable

La declaracion de variables se las hace a travez de dos formas:
    
    let auxVariable; //Variable local. Limitada al bloque de codigo.
    var auxVariable; //Variable global

### Iteradores

**for:** Revizar el siguiente link: https://www.typescriptlang.org/docs/handbook/iterators-and-generators.html

	let list = [4, 5, 6];

	for (let i in list) {
	   console.log(i); // "0", "1", "2", Posiciones
	}

	for (let i of list) {
	   console.log(i); // "4", "5", "6", Objeto
	}

**in vs of:** **in** debuelve itera el indice de la lista al indice mientras que **of** itera cada elemento de la lista 

### Templates Literales

    let a= 1;
    let b= 2;

    let texto = `Hola ${a} 
                ${b}`;
    console.log(texto);

### Destructuracion de Objetos

    let avenger= {
        nombre:'Lenin',
        claver:'clave',
        poder:'Juegos'
    }
    let { nombre, clave, poder } = avenger;
    console.log(nombre,clave,poder);

### Modulos

Un modulo permite solo los JS nesesarios que el ususario usara. En TypeScript para la utilizacion de un modulo se utiliza la palabra reservada **export**. Y para la importacion se utiliza la siguiente sintaxis: **import { Elementos a Importar } from './Path que contiene los elementos a importar'**

**export:** Este prefijo se utiliza para indicar que es una clase publica la cual es exportable por otras clases.

**person.ts**

    export class Person{
        firstName:string;
        lastName:string;
        age:number;
        constructor(firstName:string, age:number){
            this.firstName=firstName;
            this.age=age;
        }
        printPerson(){
            console.log(`Persona: 
            Primer Nombre: ${this.firstName}, Segundo Nombre: ${this.lastName}, Edad: ${this.age}`);
        }
    }
    export class Estudent{
        level:string;
    }



**Anidacion de importaciones index.ts**

    export {Person} from './Person';
    export {Car} from './Car';
    export {Work} from './Work';

**Uso Import**

    //Uso comun
    import { Person, Estudent  } from './Person';
    //Uso de anidacion
    import { Person, Car, Work } from './index';

### Decoradores

Son funciones las cuales se acoplan a una clase.

    //En tsconfig.json habilitar experimentalDecorators

    function consola (constructor:Function ){
        console.log( constructor );
    }

    @consola
    class Villano{
        constructor( public nombre:string ){

        }
    }

**tsconfig.json**

    {
        "compilerOptions":{
            "experimentalDecorators":true
        }
    }

### Bibliografía

**Documentacion TypeScript(tsconfig.json):** http://www.typescriptlang.org/docs/handbook/tsconfig-json.html

**Iteradores TypeScript:** https://www.typescriptlang.org/docs/handbook/iterators-and-generators.html

**Type Script:** https://www.udemy.com/curso-de-angular-4-desde-cero-hasta-profesional/learn/v4/t/lecture/6807038?start=15