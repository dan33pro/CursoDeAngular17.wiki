# Creando tu primer proyecto en Angular

Para instalar Angular debemos correr:
```npm
npm i @angular/cli -g
```
> Recuerda tener instalada una versión actualizada de Node.js y NPM.

## Inicializando un proyecto
1. El primer comando para inicializar un proyecto es:
```npm
ng new [nombre de la app] --skip-tests
```
> La bandera --skip-tests es solo porque en este proyecto aun no nos vamos a preocupar por las pruebas unitarias.

2. Vamos a dejar las opciones para este proyecto con **CSS**, y sin **SSR and SSG**(Server-Side Rendering (SSR) and Static Site Generation (SSG/Prerendering).

3. Abrimos el proyecto en nuestro editor de código preferido, y dentro de la carpeta `src` podemos borrar el contenido de `app.component.html` y poner solo un `<h1></h1>`.

4. Desde la terminal podemos correr:
```npm
ng serve
```
> Esto iniciara nuestro servidor de desarrollo.

5. Ahora vamos a imprimir una variable en nuestro `HTML` para esto abrimos nuestro `app.component.ts`, ahí veremos la configuración del componente y los archivos enlazados.
6. En la clase que se exporta vamos a agregar una variable, el archivo quedaría así:
```ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css'
})
export class AppComponent {
  welcome = 'Hola!';
}
```

7. En nuestro `app.component.html` imprimimos la variable así:
```html
<h1>Hola Este es pmi primer proyecto</h1>
<h2>{{ welcome }}</h2>
```
8. Ahora, si queremos una lista con los valores de un Array, tenemos que usar una **directiva de control**, primero agregamos nuestro Array en el `app.component.ts`:
```ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet, CommonModule],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css'
})
export class AppComponent {
  welcome = 'Hola!';
  tasks = [
    'Instalar el Angular CLI',
    'Crear proyecto',
    'Crear componentes'
  ];
}
```
> No olvides importar `CommonModule` y agregarlo en el `@Component`.

9. La directiva de control la agregamos en el `app.component.html` para este caso un `ngFor`:
```html
<h1>Hola Este es pmi primer proyecto</h1>
<h2>{{ welcome }}</h2>
<ul>
  <li *ngFor="let task of tasks">
    {{ task }}
  </li>
</ul>
```

Esta es la sintaxis previa que es importante entender, pero ahora se está usando una nueva sintaxis, que revisaremos también.

# Implementando estilos
1. Para crear páginas en Angular podemos usar el comando:
```npm
ng g component pages/home
```
> El ultimo campo es la ruta, en este caso es una pagina y se llama home.

2. Ahora vamos a crear otra para probar cosas de Angular:
```npm
ng g component pages/labs
```

3. Vamos a mover el `HTML` y nuestras variables generadas previamente para el componente de labs.

4. Ahora vamos a hacer un `routing` básico para mantener la lógica separada:

- En nuestro archivo `app.routes.ts` vamos a importar los componentes y agregar las rutas:
```ts
import { Routes } from '@angular/router';

import { HomeComponent } from './pages/home/home.component';
import { LabsComponent } from './pages/labs/labs.component';

export const routes: Routes = [
    {
        path: '',
        component: HomeComponent
    },
    {
        path: 'labs',
        component: LabsComponent
    }
];
```

- En nuestro `app.component.html` vamos a agregar lo siguiente:
```hmtl
<router-outlet></router-outlet>
```
> Con esto ya tenemos las rutas basicas configuradas.

5. Ahora vamos a cambiar los estilos generales, para esto vamos a reemplazar el contenido de `styles.css` que está en la raíz del proyecto con esto [styles.css](https://gist.github.com/nicobytes/ba2252b0b5ac2cbdafc40c0accd24862)

6. Hacemos lo mismo para la página del `home` tanto el `.html` como el `.css`, recursos disponibles [aquí](https://gist.github.com/nicobytes/ba2252b0b5ac2cbdafc40c0accd24862)

# Mostrando elementos (String Interpolation)
Angular transmite datos desde la lógica hasta el template con (String Interpolation), `{{}}` que nos permite no solo acceder a la lógica del `.ts` del componente, sino que también podemos hacer funciones nativas de JS como definir variables o llamar funciones.

- Ejemplo:
```html
<h1>Hola Este es mi primer proyecto</h1>
<h2>{{ welcome }}</h2>
<ul>
    <li *ngFor="let task of tasks">
        {{ task }}
    </li>
</ul>
<hr />
<h2>{{ 'Hola '.repeat(4) }}</h2>
<p>La suma de 3 + 3 es: {{3 + 3}}</p>
```

> Por defecto las variables en el alcace global de cada componenete son publicas lo que nos permite acceder a ellas desde el `.html`, sin embargo para protegerlas podemos agregar `private`, ejemplo:

```ts
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-labs',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './labs.component.html',
  styleUrl: './labs.component.css'
})
export class LabsComponent {
  welcome = 'Hola!';
  tasks = [
    'Instalar el Angular CLI',
    'Crear proyecto',
    'Crear componentes'
  ];
  name = 'Daniel';
  age = 21;
  private ocaupasion = 'Developer';
}
```

## ¿Qué más puedes hacer con String Interpolation?
- Puedes tener condiciones, como `{{ isDisabled ? 'Verdadero' : 'Falso' }}`
- Ejecutar funciones, como `{{ saludar() }}`
- Acceder a propiedades de objetos `{{ person.name }}`

# Property Binding en Angular
Es la manera que dispone Angular para controlar y modificar las propiedades de los distintos elementos de HTML. Para esto, simplemente utiliza los corchetes [] para poder modificar dinámicamente ese atributo desde el controlador.

## Utilidades
- El atributo **src** de la etiqueta <img> para modificar dinámicamente una imagen.
- El atributo **href** de un <a> para modificar un enlace.
- El atributo **value** de un <input> para autocompletar un valor de un formulario.
- El atributo **disable** de un <input> para habilitar/deshabilitar un campo de un formulario.

1. Ejemplo de `.html`:
```html
<h2>Property Binding en Angular</h2>
<img [src]="img" alt="">
<input type="text" placeholder="Your last name" [value]="lastname">
<button [disabled]="disabled" >Click me</button>
<hr>
<p>Person Name: {{ person.name }}</p>
<p>Person Age: {{ person.age }}</p>
<img [src]="person.avatar" alt="">
```
2. Su `.ts` asociado:
```ts
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-labs',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './labs.component.html',
  styleUrl: './labs.component.css'
})
export class LabsComponent {
  welcome = 'Hola!';
  tasks = [
    'Instalar el Angular CLI',
    'Crear proyecto',
    'Crear componentes'
  ];
  name = 'Daniel';
  lastname = 'Cespedes';
  age = 21;
  disabled = false;
  img = 'https://w3schools.com/howto/img_avatar.png';
  private ocaupasion = 'Developer';

  person = {
    name: 'Nicolas',
    age: 18,
    avatar: this.img,
  }
}
```

# Event Binding: click y doble click

1. Para capturar los eventos en el `.html` podemos hacerlo con `(event)`, por ejemplo:
```html
<h2>Event Binding: click y doble click</h2>
<button (click)="clickHandler()">Click Me</button>
<button (dblclick)="clickHandler()">Double Me</button>
<hr>
<p>{{ inputTxt }}</p>
<input type="number" (change)="changeHandler($event)">
```
> Tenemos el de click, el de doble click y el de cambio en el input.

2. De lado del `.ts` tenemos que crear las funciones asociadas a estos eventos:
```ts
clickHandler() {
  alert('Hola');
}

inputTxt= '';
changeHandler(event: Event) {
  const elementInput = event.target as HTMLInputElement;
  this.inputTxt = elementInput.value;
}
```

# Event binding: keydown y keyup

El evento keydown se lanza cuando se pierde el foco sobre una tecla, por ejemplo si teclas a y luego b, se lanza hasta que se presione b:

1. Para nuestro `.html`:
```html
<h2>Event binding: keydown</h2>
<p>{{ inputTwo }}</p>
<input type="number" (keydown)="keydownHandler($event)">
```
> No es neseario pasar el evento a la función pero es más util

2. Para el `.ts`:
```ts
inputTwo= '';
keydownHandler(event: KeyboardEvent) {
  const elementInput = event.target as HTMLInputElement;
  this.inputTwo = elementInput.value;
}
```

## Aclaraciones
- El evento **keyup** si se activa al soltar la tecla que acabas de presionar.
- Tanto en **keyup** como **keydown** podemos limitar el lanzamiento del evento según la tecla que se presione o la combinación de estas:

1. En nuestro `.html`
```html
<input type="text" (keydown.shift.t)="shiftTHandlre()" placeholder="NO hagas shift + t">
```

2. En nuestro `.ts`
```ts
shiftTHandlre() {
  alert('😱');
}
```

# Modelo de reactividad con Signals
Angular Signals es un sistema que rastrea de forma granular cómo y dónde se usa su estado en una aplicación, lo que permite que el marco optimice las actualizaciones de renderizado.

## ¿Qué son las signals? 
Una signal es un envoltorio alrededor de un valor que notifica a los consumidores interesados ​​cuando ese valor cambia. Las signals pueden contener cualquier valor, desde primitivas simples hasta estructuras de datos complejas.

El valor de una signal se lee llamando a su función getter, que permite a Angular rastrear dónde se utiliza la signal.

Las signals pueden ser de escritura o de solo lectura.

# Creando un Signal en Angular

Los signals nacen como una respuesta a un problema de optimización, donde para que Angular pudiera hacer cambios sobre el DOM escuchar cambios en este, cada vez que había un evento él tenía que recorrer todo el DOM para saber en donde estaba la diferencia, ahora los eventos son directos a través de esto, mejorando la optimización.

1. En nuestro `.ts` creamos el signal y una función para modificar su valor:
```ts
dream=signal('Carol');
setDream(event: KeyboardEvent) {
  const elementInput = event.target as HTMLInputElement;
  this.dream.set(elementInput.value);
}
```
2. Ahora en nuestro `.html` llamos al **signal** y agregamos un input para cambiar su valor:
```html
<h2>Creando un Signal en Angular</h2>
<p>Donde estas {{ dream() }} ?</p>
<input type="text" (keyup)="setDream($event)" placeholder="El nombre de tu amad@">
```
> La diferencía a nivel de sintaxis es que como ya no es un valor primitivo, lo llamamos a través del get `dream()` y lo modificamos a través del `.set()`.


