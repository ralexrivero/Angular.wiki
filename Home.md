# Angular

**Angular** is *JavaSCript* framework for building client-side applications that run entirely in the client browser using **HTML**, **CSS** and **TypeScript**.

## Environment

[![Ubuntu](https://img.shields.io/static/v1?label=&message=Ubuntu&color=E95420&logo=Ubuntu&logoColor=E95420&labelColor=2F333A)](https://ubuntu.com/)<!-- ubuntu -->
[![Bash](https://img.shields.io/static/v1?label=&message=GNU%20Bash&color=4EAA25&logo=GNU%20Bash&logoColor=4EAA25&labelColor=2F333A)](https://www.gnu.org/software/bash/)<!-- bash -->
[![Docker](https://img.shields.io/static/v1?label=&message=Docker&color=2496ED&logo=Docker&labelColor=2F333A)](https://hub.docker.com)<!-- docker -->

[![Git](https://img.shields.io/static/v1?label=&message=Git&color=F05032&logo=Git&logoColor=F05032&labelColor=2F333A)](https://git-scm.com/)<!-- git -->
[![Github](https://img.shields.io/static/v1?label=&message=GitHub&color=181717&logo=GitHub&logoColor=f2f2f2&labelColor=2F333A)](https://github.com)<!-- github -->

[![VS Code](https://img.shields.io/static/v1?label=&message=Visual%20Studio%20Code&color=007ACC&logo=Visual%20Studio%20Code&logoColor=007ACC&labelColor=2F333A)](https://code.visualstudio.com/)<!-- vs code -->

[![node.js](https://img.shields.io/static/v1?label=&message=Node.js&color=339933&logo=Node.js&logoColor=339933&labelColor=F5F5F5)](https://nodejs.org/en/)<!-- Node.js -->
[![TypeScript](https://img.shields.io/static/v1?label=&message=TypeScript&color=3178C6&logo=TypeScript&logoColor=3178C6&labelColor=2F333A)](https://www.typescriptlang.org/)<!-- TS -->
[![Angular](https://img.shields.io/static/v1?label=&message=AngularJS&color=E23237&logo=AngularJS&logoColor=E23237&labelColor=F5F5F5)](https://angularjs.org/)<!-- Angular.js -->

[![Bootstrap](https://img.shields.io/static/v1?label=&message=Bootstrap&color=7952B3&logo=Bootstrap&logoColor=7952B3&labelColor=2F333A)](https://getbootstrap.com/)<!-- Bootstrap -->
[![Font Awesome](https://img.shields.io/static/v1?label=&message=Font%20Awesome&color=528DD7&logo=Font%20Awesome&logoColor=528DD7&labelColor=F5F5F5)](https://fontawesome.com/)<!-- Font Awesome -->

- `Angular CLI`

`npm` `dependencies` are packages required for development and deployment
`npm` `devDependencies` are packages required for development only

## Getting Started

- `docker run -d -it --rm --name node -v /home/ralex/code/:/code --network=host node-alp-18:1.0` to start a container with node.js
- `docker exec -it node sh` to enter the container
- `cd` the project directory
- `npm i` to install *dependencies* (node_modules) and *devDependencies* from `package.json`
- `npm start` to start the application
- `npm install -g @angular/cli` to install Angular CLI
- `ng new my-app --prefix pm` to create a new Angular application with prefix `pm`

> `--prefix` is the prefix for the generated selectors. The default prefix is `app`. The prefix is used to generate the selectors for the components, directives, and pipes.

## TypeScript

> **TypeScript** is a typed superset of **JavaScript** that compiles to plain **JavaScript**.

## Components

**Components** are one of the building blocks of an *Angular* application. They are self-contained units of functionality that can be reused throughout your application. Components typically have their own template, styles, and data that they manage. They can also communicate with other components using input and output properties.

> A *component* is a class that controls a portion of the screen — a *view* — through its associated template.

```typescript
import { Component } from '@angular/core';

// decorator specifies the Angular metadata for the component
@Component({
  selector: 'pm-root', // selector is used to identify the component in the template
  template: `
    <div>
      <h1>{{pageTitle}}</h1>
      <pm-products></pm-products>
    </div>
  `, // defines the component's HTML content
  styleUrls: ['./app.component.css'] // style
})

export class AppComponent {
  pageTitle: string = 'Acme Product Management'; // property
}
```

### App Component

By convention the component class name is the same as the component name with the first letter capitalized. The component class name is used in the `@Component` decorator's `selector` property to identify the component in the template. The main component is named `AppComponent` and is located in the `app.component.ts` file.

## Bootstrapping the Application

*Directives* are custom **HTML** elements that **Angular** can use to extend the **HTML** syntax.

## Templates, Directives, and Data Binding

**Templates** are the views that are rendered in the browser. They are written in **HTML** and can contain **Angular** directives and **data binding** expressions.

**Directives** are classes that add additional behavior to elements in the **HTML** template. They are used to extend the **HTML** syntax.

**Data binding** is the mechanism for coordinating the behavior of the **HTML** template with the behavior of the component class.

### Templates

#### inline template

Inline templates are defined using the `template` property of the `@Component` decorator. Using backticks allows the template to span multiple lines.

#### external template

External templates are defined using the `templateUrl` property of the `@Component` decorator. The template is loaded from the specified URL.

```typescript
import { Component } from '@angular/core';

@Component ({
  selector: 'pm-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})

export class AppComponent {
  pageTitle: string = 'Acme Product Management';
}
```

```html
<div>
  <h1>{{pageTitle}}</h1>
  <pm-products></pm-products>
</div>
```
