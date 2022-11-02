# Estructura básica de un Modulo
* Class: Todo modulo es una clase
* @NgModule-> Decorador que indica que la clase es un Modulo; recibe como parámetro lo siguiente
  * **declarations**: Registramos los módulos que hemos hecho.
  * **imports**: 
  * **providers**: 
  * **bootstrap**: Indica el/los módulo que se va a renderizar al momento de cargar el aplicativo; que están definidos en el archivo index.html.
    * NOTA: Tener en cuenta que al momento de cambiar y/o agregar un componente; tambien debemos de cambiar y/o agregar el selector dentro del archivo index.html

```
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

```