# .browserslistrc
* Compabilidad de Angular con los navegadores

# .editorconfig
* Indica las Buenas prácticas de formato

# .gitignore
* Archivo utilizado por Git, para ignorar archivos y/o carpetas al momento de subir al repositorio 

# angular.json
* Configuración del proyecto de Angular

# karma.conf.js
* Libreria que sirve para visualizar los resultados del testing

# tsconfig.json
* Configuración por defecto del TS que ha creado Angular

# tsconfig.app.json
* Configuración adicionales que se realiza al tsconfig.json al momento de **compilar el proyecto**

# tsconfig.spec.json
* Configuración adicionales que se realiza al tsconfig.json que se utiliza para el **testing**

# package.json
* Indica las dependencias del proyecto que se han instalado (librerias) y sus respectivas versiones

# package-lock.json
* Indica las dependencias de las librerias que están instalado en el proyecto y sus respecitvas versiones

***

# Carpeta src
## favicon.ico
* Icono de la pestaña

## index.html
* Archivo donde Angular trabaja; todo el renderizado se va a realizar sobre este archivo

## main.ts
* Archivo que va a llamar el servidor de angular para levantar el proyecto (Es el primer archivo que se ejecuta)
* El main.ts ejecuta el archivo app.module.ts
* El archivo app.module.ts ejecuta el app.component.ts

## polyfills.ts
* Parches para el navegador

## styles.scss
* Archivos de estilos global

## test.ts
* Archivo que va a llamar al momento de realizar el testing

## Carpeta app
* Carpeta que incluye todo nuestro código

## Carpeta assets
* Carpeta donde vamos a colocar todos nuestros archivos estáticos (Imagenes, logos, videos,audios, etc) todo lo que queremos que angular no compile

## Carpeta environments
* Especificamos los ambientes de trabajo que tenemos (por defecto angular crea el ambiente de producción y el de desarrollo)
