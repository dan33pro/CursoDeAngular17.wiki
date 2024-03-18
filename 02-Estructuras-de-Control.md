# Directivas de Control
1. Para usar nuestras directivas de control en nuestra ruta principal comenzamos por importar `CommonModules` y `Signal`, luego vamos ha agregar un nuevo signal con nuestra lista de tareas, esto en nuestro `home.component.ts`:
```ts
import { Component, signal } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-home',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './home.component.html',
  styleUrl: './home.component.css'
})
export class HomeComponent {
  tasksTwo = signal([
    'Instalar el Angular CLI',
    'Crear proyecto',
    'Crear componentes',
    'Crear servicios'
  ]);
}
```

2. luego renderizamos los elementos de nuestra lista en nuestro `.html` especificamente con la maquetación del item que necesitamos:
```html
<li *ngFor="let task of tasksTwo()">
    <div class="view">
        <input class="toggle" type="checkbox" />
        <label>{{task}}</label>
        <button class="destroy"></button>
    </div>
    <input class="edit" value="Buy a unicorn" />
</li>
```

# Uso de ngFor

Ahora queremos que nuestra lista sea dinamica, para que cuando se agregue una nueva tarea en nuestro input, la agregemos a nuestra lista.

1. Creamos un metodo para recibir la nueva tarea en nuestro `.ts`:
```ts
changeHandler (event: Event) {
  const input = event.target as HTMLInputElement;
  const newTask = input.value;
  this.tasks.update((tasks) => [...tasks, newTask]);
}
```

2. En nuestro input agregamos el event binding, queadría así:
```html
<input class="new-todo" placeholder="Type new todo" autofocus type="text" (change)="changeHandler($event)" />
```

3. Ahora creamos una función en nuestro `.ts` para controlar la eliminación de tareas por el `ID`:
```ts
deleteTask (index: number) {
  this.tasks.update((tasks) => tasks.filter((task, i) => i !== index))
}
```

4. Luego en nuestro `.html` agregamos a nuestra directiva de control el `index` y agregamos el **event binding** a el **button** de eliminación:
```ts
<li *ngFor="let task of tasks(); index as i">
    <div class="view">
        <input class="toggle" type="checkbox" />
        <label>{{task}}</label>
        <button class="destroy" (click)="deleteTask(i)"></button>
    </div>
    <input class="edit" value="Buy a unicorn" />
</li>
```

# ngFor para objetos

Ahora vamos a actualizar nuestra logica para que ya las tareas no sean **Strings** sino objetos de tipo tarea.

1. Para esto lo primero es crear nuestro modelo de tarea, así que creamos un directorio `models` en `src/app/` y dentro un archivo `task.model.ts` con:
```ts
export interface Task {
    id: number;
    title: string;
    completed: boolean;
};
```

2. Para agregar este modelo como la base para nuestras tareas, vamos a modificar nuestro `.ts` de la siguiente forma, primiero importamos el modelo:
```ts
import { Task } from './../../models/task.model';
```

3. Donde declaramos nuestro arreglo de tareas le indicamos el tipo de datos que va a almacenar:
```ts
tasks = signal<Task[]>([
  {
    id: Date.now(),
    title: 'Instalar el Angular CLI',
    completed: false
  },{
    id: Date.now(),
    title: 'Crear proyecto',
    completed: false
  },{
    id: Date.now(),
    title: 'Crear componentes',
    completed: false
  },{
    id: Date.now(),
    title: 'Crear servicios',
    completed: false
  }
]);
```

4. Modificamos `changeHandler()` para que ya no tenga la resposabilidad de añadir la tarea si no solo de controlar el evento y agregamos el metodo para agregar la tarea:
```ts
changeHandler (event: Event) {
  const input = event.target as HTMLInputElement;
  const titleTask = input.value;
  this.addTask(titleTask);
}

addTask (title: string) {
  const newTask = {
    id: Date.now(),
    title,
    completed: false,
  };
  this.tasks.update((tasks) => [...tasks, newTask]);
}
```

5. Ahora hacemos el ajuste en nuestro `.html` para que ya no sea solo `task` lo que intente renderizar sino `task.title`:
```html
<li *ngFor="let task of tasks(); index as i">
    <div class="view">
        <input class="toggle" type="checkbox" />
        <label>{{ task.title }}</label>
        <button class="destroy" (click)="deleteTask(i)"></button>
    </div>
    <input class="edit" value="Buy a unicorn" />
</li>
```

