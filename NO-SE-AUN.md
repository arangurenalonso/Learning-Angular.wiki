# Interpolaciones de Angular
* Mostrar los campos dentro del template del componente


```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'amb-home',
  templateUrl: './home.component.html',
  styleUrls: ['./home.component.scss']
})
export class HomeComponent implements OnInit {
  title="Bienvenido"

  constructor() { }

  ngOnInit(): void {
  }

}


<p>{{title}}</p>


h1{
    color: red;
}

```