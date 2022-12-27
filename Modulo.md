# Estructura básica de un Modulo
* Class: Todo modulo es una clase
* @NgModule-> Decorador que indica que la clase es un Modulo; recibe como parámetro lo siguiente
* **declarations**: Registramos los elementos internos del módulo como: (pipes, directivas,components); tener en cuenta que solo se puede declarar 1 componente en 1 solo módulo.
* **providers**: 
* **bootstrap**: Indica el/los módulo que se va a renderizar al momento de cargar el aplicativo; que están definidos en el archivo index.html.
  * NOTA: Tener en cuenta que al momento de cambiar y/o agregar un componente; tambien debemos de cambiar y/o agregar el selector dentro del archivo index.html
> Modulos compartidos -> Cuando trabajemos con módulos compartidos
* **imports**: Importamos módulos externos para que puedan ser usados dentro del módulo
* **exports**: Indicamos los elementos interno (pipes, directivas,components) del componente que van a ser visible en otros módulos al momento de importarlo.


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