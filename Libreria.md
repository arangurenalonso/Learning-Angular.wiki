# Bootstrap
* Ejecutar el comando en la terminal
```
npm install bootstrap
npm install bootstrap@4.6.2
```
* Vincular Bootstrap con el proyecto en el archivo angular.json 
```
        "build": {
          "options": {
            "styles": [
              "projects/app-ambulance/src/styles.scss",
              "node_modules/bootstrap/dist/css/bootstrap.min.css"
            ],
            "scripts": [
              "node_modules/bootstrap/dist/js/bootstrap.min.js"
            ]
          },
         }
```
# fontawesome
* npm i @fortawesome/fontawesome-free
* Vincular fontawesome con el proyecto en el archivo angular.json 
```
        "build": {
          "options": {
            "styles": [
              "projects/app-ambulance/src/styles.scss",
              "node_modules/@fortawesome/fontawesome-free/css/all.css"
            ],
            "scripts": [
              "node_modules/bootstrap/dist/js/bootstrap.min.js"
            ]
          },
         }
```
