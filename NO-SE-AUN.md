# Interpolaciones de Angular
* Definir una interpolación: Las interpolación se definen dentro del HTML se debe colocar entre dos llaves {{ expresión }} lo que se quire evaluar
* Sirve para:
  * Evaluar una expresión usando JS como 1+1 
  * Mostrar atributos del TS dentro del template del componente

![image](https://user-images.githubusercontent.com/69709834/199597314-6518b3b3-f5e0-4ca9-8b81-e108eb8de152.png)
# Cargar componente
<p><b>NOTA:</b> Cada componente tiene comportamiento único, debido a que se crea una instancia de clase cada vez que se carga un componente; es decir si un componente es cargado/inyectado varias veces, cada uno de ellos tiene un comportamiento único; ya que, se crea una instancia de clase cada vez que es cargado, por ende son diferentes de los otros; por este motivo cada componente es totalmente individual</p>

* A través del selector.

![image](https://user-images.githubusercontent.com/69709834/199740643-bf3d2b29-9108-43c2-a0a2-9102e08b198e.png)

* A través de las rutas 
* Carga dinámica