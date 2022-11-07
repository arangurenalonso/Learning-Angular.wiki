# Inputs y OutPuts
## Input
* Envian valor desde el componente padre al componente hijo 
* Los inputs que definimos se pasan como atributos

```
import { Component } from '@angular/core';
import { User } from './users/model/user.model';

@Component({
  selector: 'amb-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.scss']
})
export class AppComponent {

  title = 'appAmbulance';
  user:User={name:"Alonso",age:30}

}



<h1>{{title}}</h1>
<amb-users [user]="user"></amb-users>


import { Component, OnInit,Input } from '@angular/core';
import { User } from './model/user.model';

@Component({
  selector: 'amb-users',
  templateUrl: './users.component.html',
  styleUrls: ['./users.component.scss']
})
export class UsersComponent implements OnInit {

  constructor() { }
  @Input ()user:User=new User()

  ngOnInit(): void {
  }

}


<p>Username: {{user.name}} - Age: {{user.age}}</p>


```


## OutPuts 
* Envia valor desde el componente hijo hasta el componente padre
* los inputs que definamos se pasan como atributos
