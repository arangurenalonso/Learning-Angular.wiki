# Nomenclatura
* El nombre del archivo de componente debe tener como primera extención component y como segunda extención el ts que indica que es un archivo TypeScript.
  * <nombre componente minuscula>.component.ts Ejm: home.component.ts

# Estructura básica de un componente
* Class: Todo componente es una clase
* @Component -> Decorador que indica que la clase es un componente; recibe como parámetro lo siguiente
  * **selector**: Parámetro obligatorio; donde definimos el selector que utilizaremos para cargar el componente dentro de de otros componentes; el selector se puede definir como:
      * Etiqueta: Usualmente usamos selectores tipo etiqueta para llamar a los componentes
        * Ejemplo -> selector: 'amb-home'; busca dentro del template alguna etiqueta definido con el nombre del selector
      * Clase: No es usado
        * Ejemplo -> selector: '.amb-home',  busca una etiqueta que tenga la clase definida en el selector.
      * Atributo: Usualmente usamos para las directivas
        * Ejemplo -> selector: '[amb-home]', busca cualquier etiqueta que tenga el atributo definido en el selector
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

# Registro de un componente
<p>Todo componente debe estar registrado dentro de un módulo</p>

* No puedes registrar los componentes en más de 1 módulo
* Para usar un componente de un módulo en otro módulo se debe de importar el módulo que contiene el componente dentro del otro módulo donde se desea usar el componente.
* Los componentes que están registrados dentro del mismo módulo; por defecto se pueden ver entre ellos; es decir un componente solo es visible y usado por los componentes registrados dentro del mismo módulo.
* El componente es registrado dentro del módulo en el parametro declarations; especificando el nombre de la clase del componente

![image](https://user-images.githubusercontent.com/69709834/199563826-58a3e192-b114-453e-9c6a-40d2fb3e828a.png)

# Cargar componente en otro componente
<p><b>NOTA:</b> Cada componente tiene comportamiento único, debido a que se crea una instancia de clase cada vez que se carga un componente; es decir si un componente es cargado/inyectado varias veces (Mediante la directiva ngfor o colocando el selector varias veces), cada uno de ellos tiene un comportamiento único; ya que, se crea una instancia de clase cada vez que es cargado, por ende son diferentes de los otros; por este motivo cada componente es totalmente individual</p>

## A través del selector.
* El llamado del componente se realiza a través del selector definido en el componente
* El Selector puede estar definido de 3 maneras
  * Selector de etiqueta: `<amb-home></amb-home>` **Selector Por defecto para componentes**
  * Selecto de clase: `<div class=".amb-home"></div>`.
  * Selecto de Atributo: `<div amb-home></div>`.
![image](https://user-images.githubusercontent.com/69709834/199740643-bf3d2b29-9108-43c2-a0a2-9102e08b198e.png)

## A través de las rutas 


## Carga dinámica

# Atributo de Componente (campo del componente)
* El HTML Vinculado al componente solo puede usar los Atributos y/o Métodos definidos dentro de la clase del componnente asociado en el TS; es decir el template solo hace referencia a las propiedades y metodos definidos dentro de la clase del componente.
* El HTML del componente no puede hacer referencia a una propiedad de otra clase, tiene que ser necesariamente una propiedad o un método de la clase.




