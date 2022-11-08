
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
  * NOTA 1: Como comentamos en el punto anterior al dar click en el boton del **"Componente Hijo - N°2"** cambia los atributos del campo "user", pero como este campo es una variable que viene como referencia desde el componente padre, al cambiar los atributos en el componente hijo y/o en el componente padre se van a ver afectados todos los campos donde se tenga la misma referencia; por tal motivo el cambio realizado en los atributos en el "Componente Hijo - N°2" también se va a ver reflejado en el campo del **"Componente Padre"** y a su vez en todos los campos de los componentes hijos que hacen referencia a esta variable; es por ello que que a pesar que el cambio se realizó en el  "Componente Hijo - N°2" también afecto al "Componente Hijo - N°1".

  * NOTA 2: lo mencionado anteriormente solo funciona si no se cambia la instancia de objeto pasado por referencia; es decir si se cambia los atributos del objeto pasado, en el caso que se cambia la instancia, los cambios solo se van a ver reflejado en el componente hijo, salvo que el cambio se realize en el componente padre, en ese caso los cambios se van a ver reflejado en los componentes hijos que reciben la variable de referencia.
  * NOTA 3: En el caso de las variables de datos primitivos como string, number, boolean; si el cambio se realiza en el componente hijo solo se va a ver reflejad dentro del componente hijo; ya que la referencia cambia.    

![image](https://user-images.githubusercontent.com/69709834/200444864-f0fcc1dc-8ab0-4ca7-b6e5-026218e7dd6c.png)



## OutPuts 
* Envia valor desde el componente hijo hasta el componente padre
* los inputs que definamos se pasan como atributos
