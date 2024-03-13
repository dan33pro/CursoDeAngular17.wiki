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
1. Para crear paginas en Angular podemos usar el comando:
```npm
ng g component pages/home
```
> El ultimo campo es la ruta, en este caso es una pagina y se llama home.

2. Ahora vamos a crear otra para probar cosas de Angular:
```npm
ng g component pages/labs
```

3. Vamos a mover el `HTML` y nuestras variables creadas previamente para el componente de labs.

4. Ahora vamos a hacer un `routing` basico para mantener la logica separada:

- En nuestro archivo `app.routes.ts` vamos a importar los componentes y agregar las rutas:
```ts
import { Routes } from '@angular/router';

import { HomeComponent } from './pages/home/home.component';
import { LabsComponent } from './pages/labs/labs.component';

export const routes: Routes = [
    {
        path: 'home',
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

