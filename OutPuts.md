
# OutPuts 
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

![image](https://user-images.githubusercontent.com/69709834/207064744-fe659536-bdc8-4a3a-a222-ea2c9365c861.png)

