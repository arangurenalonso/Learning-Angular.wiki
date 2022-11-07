
# Inputs y OutPuts
## Input
* Finalidad: Pasar uno o más objetos desde el componente padre al componente hijo.
* Definir un @Input() dentro del componente hijo para cada objeto que se va a enviar desde el componente padre.
* Inyectamos el componente hijo dentro del componente padre a través del selecto de su selector.
* Los @Inputs que definimos en el componente; se convierten en atributos del selector del componente
* El objeto que se envia del componente se hace a través del atributo que se desea asociar

![image](https://user-images.githubusercontent.com/69709834/200413903-abe4389d-db90-4888-b17d-04e60435045b.png)

* IMPORTANTE: Al momento de enviar el objeto se envia la variable por referencia; significa que además de pasar el valor tambien se pasa la referencia a la variable original. De este modo, si el valor cambia dentro del componente hijo, también cambiará en la variable original y de todos los componentes que se haya pasado esta variable por referencia.
*  Ejemplo:
![image](https://user-images.githubusercontent.com/69709834/200431061-2ae97354-0230-44d5-ae06-9c653b2e1720.png)

## OutPuts 
* Envia valor desde el componente hijo hasta el componente padre
* los inputs que definamos se pasan como atributos
