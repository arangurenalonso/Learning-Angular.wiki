# Conceptos Básico
## defer
* Significa que el script se va a descargar pero no se va a ejecutar hasta que el HTML se haya renderizado, se haya mostrado por completo
* Al colocar un script es importante usar el defer paa que se ejecute el script una vez que se hayan cargado todos los elementos asi ya no tendremos problemas q no encuentra alguna referencia Ejemplo:
```
    <script
      src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.2/dist/js/bootstrap.bundle.min.js"
      defer
    ></script>
```

## Definir una variable
* <nombre_variable>:<Tipo_Dato>=new User();
* En TypeScript siempre los campos debe tener asignado un valor
* Para que una variable pueda recibir valores nulos
  * let user?:User;


## Decorador
* Que es? Función que agrega funcionalidades (Atributos o métodos) a una clase, propiedad, método o a un parametro. 
* los decoradores no funcionan en tiempo de ejecución sino en tiempo de compilación, antes de ejecutar el programa.
* todos los decoradores de javascript empiezan con @
* Todos los decoradores pertenecen a la librería de Angular '@angular/core';



***


![image](https://user-images.githubusercontent.com/69709834/200078247-2e47d2ca-8857-410d-8232-971027683517.png)
