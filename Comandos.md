# Comandos Node
## Visualizar las Librerias instaladas de forma global
* npm -g list
## Instalar las librerias del package.json
* npm install

# Comandos Angular
<p>ng -> interfaz de comando de angular</p>

## Crear Proyecto
* Crear el proyecto + la aplicación
```
ng new <Nombre del proyecto>
```
* Crear el proyecto + la aplicación con prefijo -> (Prefijo del nombre del selector)
```
ng new <Nombre del proyecto> --prefix <Nombre de prefijo>
```
* Crear el proyecto sin la aplicación

```
ng new <Nombre del proyecto> --create-application=false
```
* Crear el proyecto de tipo aplicación (Este comando se ejecuta dentro del proyecto creado anteriormente

```
ng generate application <Nombre de la aplicación> --prefix <Nombre de prefijo>

ng g application <Nombre de la aplicación> --prefix <Nombre de prefijo>
```

## Levantar el proyecto
* Levantar el proyecto en el puerto por defecto 4200
<p><b>NOTA:</b> A partir de la Versión 12 al momento de levantar el proyecto se genera la cache de Angular; esto nos ayuda para refrescar los cambios más rápido; ya que utiliza la cache y solamente vuelve a genera nuevamente los archivos que han sido modificado, antes se genera tenia que transpilar todo para visualizar los cambios.</p>
<p><b>NOTA:</b> CTRL + S para detener la aplicación.</p>

```
ng serve

ng s
```

* Abrir en el navegador por defecto configurada en cada computadora

```
ng serve --open

ng serve --o
```
* Abrir en un diferente puerto

```
ng serve --port 4500
```

## Generador de Angular
### Crear un componente
<p><b>NOTA 1: </b>Al no especificar ningún módulo; automaticamente angular lo une al modulo de la carpeta donde se está creando el componente o el más próximo</p>
<p><b>NOTA 2: </b>El nombre del componente, debe definirse como camel case</p>

* Forma básica
```
ng generate component <nombre del componente> 
ng g c <nombre del componente>
```
* Sin generar algún archivo testing

```
ng g c <nombre del componente> --skip-tests
```

* Sin generar algún archivo HTML

```
ng g c <nombre del componente> --inline-template
```
* Sin generar algún archivo CSS
```
ng g c <nombre del componente> --inline-style
```
* Crear los archivos sin estar dentro de una carpeta 
```
ng g c <nombre del componente> --flat
```

