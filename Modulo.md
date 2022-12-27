# Estructura básica de un Modulo
* Class: Todo modulo es una clase
* @NgModule-> Decorador que indica que la clase es un Modulo; recibe como parámetro lo siguiente
  * **declarations**: Registramos los componentes internos del módulo; tener en cuenta que solo se puede declarar 1 componente en 1 solo módulo.
  * **providers**: 
> Modulos compartidos
  * **imports**: Importamos módulos externos para que puedan ser usados dentro del módulo
  * **exports**:  elemento interno del componente sea visible del módulo, al momento de importarlo en otro módulo.
    * Hacer visible un componente de un módulo A en el módulo B

```
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { TodoAddComponent } from './todo-add/todo-add.component';
import { TodoFooterComponent } from './todo-footer/todo-footer.component';
import { TodoItemComponent } from './todo-item/todo-item.component';
import { TodoListComponent } from './todo-list/todo-list.component';
import { TodoPageComponent } from './todo-page/todo-page.component';

@NgModule({
  declarations: [
    TodoAddComponent,
    TodoFooterComponent,
    TodoItemComponent,
    TodoListComponent,
    TodoPageComponent
  ],
  imports: [
    CommonModule
  ],
  exports: [
    TodoPageComponent
  ]
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

```