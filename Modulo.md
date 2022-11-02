# Estructura básica de un Modulo
* Class: Todo modulo es una clase
* @NgModule-> Decorador que indica que la clase es un Modulo; recibe como parámetro lo siguiente
  * **declarations**: Registramos los módulos que hemos hecho.
  * **imports**: 
  * **providers**: 
  * **bootstrap**: Indica el módulo de inicio; módulo que se va a mostrar al momento de levantar el proyecto.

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