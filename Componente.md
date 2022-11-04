# Conceptos Básico
## Decorador
* Que es? Función que agrega funcionalidades (Atributos o métodos) a una clase, propiedad, método o a un parametro. 
* los decoradores no funcionan en tiempo de ejecución sino en tiempo de compilación, antes de ejecutar el programa.
* todos los decoradores de javascript empiezan con @
* Todos los decoradores pertenecen a la librería de Angular '@angular/core';



***

# Nomenclatura
* El nombre del archivo de componente debe tener como primera extención component y como segunda extención el ts que indica que es un archivo TypeScript.
  * <nombre componente minuscula>.component.ts Ejm: home.component.ts

# Estructura básica de un componente
* Class: Todo componente es una clase
* @Component -> Decorador que indica que la clase es un componente; recibe como parámetro lo siguiente
  * **selector**: Parámetro obligatorio; donde definimos el selector que utilizaremos para cargar el componente dentro de de otros componentes; el selector se puede definir como:
      * Etiqueta: Usualmente usamos selectores tipo etiqueta para llamar a los componentes
        * Ejemplo -> selector: 'amb-home',
      * Clase: No es usado
        * Ejemplo -> selector: '.amb-home',
      * Atributo: Usualmente usamos para las directivas
        * Ejemplo -> selector: '[amb-home]',
  * **templateUrl**: Parámetro obligatorio; vinculo un archivo HTML al componente en donde definimos el codigo HTML que se va a renderizar. 
  * **styleUrls**: Parámetro optativo; definimos las reglas de estilos para nuestros compoenntes.
    * Puedo definir varias reglas de estilos 
    * Los estilos definidos solo son aplicables dentro del template del componente; es decir angular encapsula los estilos al componente
![image](https://user-images.githubusercontent.com/69709834/199596370-2105e791-ec85-47e6-b9df-d4878e452fb9.png)

* Export: Para que la clase sea visible y pueda ser importada dentro del módulo
* Campo: Es como una propiedad de la clase
  * Ejemplo: title = 'home';

```
import { Component } from '@angular/core';

@Component({
  selector: 'amb-home',
  templateUrl: './home.component.html',
  styleUrls: ['./home.component.scss']
})
export class HomeComponent {
  title = 'home';
}

```
* Todo componente debe estar registrado dentro de un módulo
  * No puedes registrar los componentes en más de 1 módulo
  * Para usar un componente de un módulo en otro módulo se debe de importar el módulo que contiene el componente dentro del otro módulo donde se desea usar el componente.
  * Los componentes que están registrados dentro del mismo módulo; por defecto se pueden ver entre ellos; es decir un componente solo es visible y usado por los componentes registrados dentro del mismo módulo.
  * El componente es registrado del parametro de declarations; colocamos el nombre de la clase

![image](https://user-images.githubusercontent.com/69709834/199563826-58a3e192-b114-453e-9c6a-40d2fb3e828a.png)

#  Llamado del componente en otro HTML
* El llamado del componente se realiza a través del selector definido en el componente
  * Selector de etiqueta: `<amb-home></amb-home>`.
  * Selecto de clase: `<div class=".amb-home"></div>`; es decir busca una etiqueta que tenga la clase definida en el selector.
  * Selecto de clase: `<div amb-home></div>`.; es decir busca cualquier etiqueta que tenga el atributo definido en el selector





