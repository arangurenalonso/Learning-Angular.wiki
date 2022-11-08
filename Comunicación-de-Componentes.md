
# Inputs y OutPuts
## Input
* Finalidad: Pasar uno o más objetos desde el componente padre al componente hijo.
* Definir un @Input() dentro del componente hijo para cada objeto que se va a enviar desde el componente padre.
* Inyectamos el componente hijo dentro del componente padre a través del selecto de su selector.
* Los @Inputs que definimos en el componente; se convierten en atributos del selector del componente
* El objeto que se envia del componente se hace a través del atributo que se desea asociar

![image](https://user-images.githubusercontent.com/69709834/200413903-abe4389d-db90-4888-b17d-04e60435045b.png)

* IMPORTANTE: Al momento de enviar el objeto se envia la variable por referencia; significa que además de pasar el valor tambien se pasa la referencia a la variable original. De este modo, si el valor cambia dentro del componente hijo, también cambiará en la variable original y de todos los componentes que se haya pasado esta variable por referencia.
* Ejemplo:
  * El boton "cambiar usuario" del "Componente Hijo - N°2"; cambia el campo "user" del componente. 
  * NOTA: Como comentamos en el punto anterior al dar click en el boton del **"Componente Hijo - N°2"** cambia el campo "user", pero como esta campo es una variable de referencia que viene desde el padre, cambia el campo del **"Componente Padre"** y a su vez cambia todas los campos de los componentes hijos que hacen referencia a esta variable del padre; es por este motivo que el cambio se ve reflejado en el "Componente Hijo - N°1" a pesar que el cambio se efectuo en el "Componente Hijo - N°2"; lo mencionado solo funciona para objetos más no para datos primitivos; ya que la referencia cambia.     

![image](https://user-images.githubusercontent.com/69709834/200444864-f0fcc1dc-8ab0-4ca7-b6e5-026218e7dd6c.png)



## OutPuts 
* Envia valor desde el componente hijo hasta el componente padre
* los inputs que definamos se pasan como atributos
