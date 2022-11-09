# Inputs y OutPuts
## Input
* Finalidad: Pasar uno o más objetos desde el componente padre al componente hijo.
* Definir un @Input() dentro del componente hijo para cada objeto que se va a enviar desde el componente padre.
* Inyectamos el componente hijo dentro del componente padre a través del selecto de su selector.
* Los @Inputs que definimos en el componente; se convierten en atributos del selector del componente y va entre corchetes []; aunque no es necesario
* El objeto que se envia del componente se hace a través del atributo que se desea asociar

![image](https://user-images.githubusercontent.com/69709834/200413903-abe4389d-db90-4888-b17d-04e60435045b.png)

* IMPORTANTE: Al momento de enviar el objeto se envia la variable por referencia; significa que además de pasar el valor tambien se pasa la referencia a la variable original. De este modo, si el valor cambia dentro del componente hijo, también cambiará en la variable original y de todos los componentes que se haya pasado esta variable por referencia.
* Ejm: El boton "cambiar usuario" del "Componente Hijo - N°2"; **cambia los atributos del campo "user" del componente, pero es la misma instancia**. 
  * Como comentamos al dar click en el boton del "Componente Hijo - N°2" cambia los atributos del campo "user", pero como este campo es una variable que viene como referencia desde el componente padre, al cambiar los atributos del objeto también se van a ver afectados todos los campos donde se tenga la misma referencia; por tal motivo el cambio realizado en los atributos del campo del "Componente Hijo - N°2" también se va a ver reflejado en el campo del "Componente Padre" y a su vez en todos los campos de los componentes hijos que hacen referencia a esta variable; es por ello que a pesar que el cambio se realizó en el  "Componente Hijo - N°2" también se reflejo en el "Componente Hijo - N°1".

![image](https://user-images.githubusercontent.com/69709834/200560919-b5c98486-5a20-45b7-86b5-749e6553f1c2.png)

* Cambiar la instancia de la variable de referencia desde el componente hijo. Ejm: El boton "cambiar usuario" del "Componente Hijo - N°2" **cambia la instancia del objeto pasado por referencia "user"**
  * los cambios solo se verían reflejados dentro del componente hijo, más no se reflejaría el cambio en los demás campos donde se hace referencia a la variable de referencia, ya que la instancia del objeto sería distinta; por tal motivo el cambio solo se vería reflejado en el componente hijo N°2 más no en el componente padre ni en los demás componentes hijo que hacen referencia a la misma instancia.
  *  NOTA: En el caso de las variables de datos primitivos como string, number, boolean; si el cambio se realiza en el componente hijo solo se va a ver reflejado dentro del componente hijo; ya que al modificar esta variable se estaría cambiando la referencia de la variable de dato primitivo.

![image](https://user-images.githubusercontent.com/69709834/200563430-00d4e98d-ad3f-4618-b0a6-ffcf45a8a208.png)

### ngOnChanges
* Al cambiar la instancia de la variable que se pasa como referencia desde el componente Padre a los componentes hijos, actualiza la referencia de la variable en los componentes hijos.
* Ejm: El boton "cambiar usuario desde el padre" del "Componente Padre" **cambia la instancia del objeto pasado por referencia "user"** desde el componente padre  
  * los cambios se veran reflejados dentro de todos los componentes hijos; los componentes hijos van a detectar (Mediante el Change Detector de Angular) el cambio realizado en el componente padre y actualizarán el valor de la variable de referencia.
  *  Cada vez que en el componente padre cambia la variable de referencia por otra instancia, ejecuta el método del ciclo de vida del componente ngOnChanges detectando el cambio que se ha realizado.
    * Tener en cuenta que los cambios producidos desde el componente hijo no llama al método ngOnChanges(),
    * Este método también se ejecuta despues de ejecutar el método ngOnInit() que también pertenece al ciclo de vida del componente, recibiendo el objeto pasado por referencia por primera vez
    * Recordar que esté método solo es invocado cuando se cuenta con variables decoradas con @Input(). Esto quiere decir que si no cuento con propiedades Input dentro de la componente hijo, el método ngOnChanges nunca será invocado.
    *  Utilizar ngOnChanges cuando se quiera detectar los cambos de las variables decoradas con @Input. recordar que solo los cambios del componente padre ejecuta esta función.
    * Recordar que los cambios desde el componente padre seguiran actualizando el valor de la propiedad del componente hijo incluso sin implementar el método ngOnChanges, el beneficio es que nos permite interceptar el cambio al momento que se realiza y poder ejecuutar otras operaciones. 
    * El método ngOnChanges() recibe como parámetro los cambios producidos en el componente padre como una instancia de SimpleChanges cuya estructura es.
```
class SimpleChange {
  constructor(previousValue: any, currentValue: any, firstChange: boolean)
  previousValue: any
  currentValue: any
  firstChange: boolean
  isFirstChange(): boolean
}
```

![image](https://user-images.githubusercontent.com/69709834/200626610-26517242-0b9c-49e5-9b18-826c5a2fcda6.png)


## OutPuts 
* Envia información desde el componente hijo hacia el componente padre
* Los @Outputs() definidos dentro del componente se convierten en atributos de salida que hace referencia a la información que va a ser emitida por el componente
* Los @Outputs son de tipo EventEmitter
  * Las salidas siempre son emisores 
  * La clase EventEmitter es una clase generica; por tal motivo se tiene que especificar el tipo de dato del valor que se está emitiendo.
* La recepción de la salida la información del componente hijo se realiza a través del atributo de salida.
  * Las salidas estan basadas en eventos; es decir para recepcionar las salidas debemos de capturar los el evento producido por el EventEmiter
  * El atributo tendrá el mismo nombre de la propiedad definida en el output.
  * Para acceder a la información emitida:
    * En el selector colocamos el nombre del atributo entre parentesis ()
    * Igualamos a un método que va a tener como argumento el evento $event; este evento va a contener al objeto que se está emitiendo con el mismo tipo de dato definido
* 

