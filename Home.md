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

## Binding

**Data binding** is the mechanism for coordinating the behavior of the **HTML** template with the behavior of the component class and often involves passing data.

Can provide data from the class to the template or from the template to the class.

### Interpolation

**Interpolation** is the mechanism for displaying data in the **HTML** template. It is a form of **one-way data binding**.

```html
<h1>{{pageTitle}}</h1>
```

Interpolation supports expressions that can be evaluated in the context of the component class. The expression is wrapped in double curly braces: `{{expression}}`. Interpolation supports concatenation of strings and calculations.

## Directives

**Directives** are classes that add additional behavior to elements in the **HTML** template. They are used to extend the **HTML** syntax.

### Angular Built-in Directives

*ngIf* and *ngFor* are built-in **Angular** directives.

#### ngIf

The `ngIf` directive is used to conditionally display a portion of the template. The `ngIf` directive is a built-in **Angular** directive that removes or recreates a portion of the DOM tree based on the value of a **JavaScript** expression.

```html
<div *ngIf="products && products.length">
  <h2>Products</h2>
  <div *ngFor="let product of products">
    <pm-product [product]="product"></pm-product>
  </div>
</div>
<div *ngIf="!products || !products.length">
  <h2>No products found</h2>
</div>
```

> Add or remove an element and its children form de **DOM** based on the value of the expression.

Expression is evaluated:

- if the expression is *truthy*, the element is added to the **DOM**
- if the expression is *falsy*, the element is removed from the **DOM**

#### ngFor

The `ngFor` directive is used to display a list of items. The `ngFor` directive is a built-in **Angular** directive that renders a **JavaScript** iterable such as an array, a **JavaScript** object, or a **JavaScript** `Map` object.

```html
<div *ngFor="let product of products">
  <pm-product [product]="product"></pm-product>
</div>
```

> The `for of` loop is a new feature in **TypeScript** that allows you to iterate over the items in an array or other iterable object.
> The main difference between the `for of` loop and the `for in` loop is that the `for in` loop iterates over the properties of an object, while the `for of` loop iterates over the values of an iterable object.

#### ngSwitch

The `ngSwitch` directive is used to conditionally display a portion of the template. The `ngSwitch` directive is a built-in **Angular** directive that removes or recreates a portion of the DOM tree based on the value of a **JavaScript** expression.

```html
<div [ngSwitch]="products?.length">
  <div *ngSwitchCase="0">No products found</div>
  <div *ngSwitchCase="1">One product found</div>
  <div *ngSwitchDefault>{{products?.length}} products found</div>
</div>
```

#### ngStyle

The `ngStyle` directive is used to set the style of an element. The `ngStyle` directive is a built-in **Angular** directive that sets one or more CSS styles on an element and is used to set the style of an element.

```html
<div [ngStyle]="{'background-color': product?.productCode === 'GDN-0011' ? 'yellow' : 'white'}">
  <pm-product [product]="product"></pm-product>
</div>
```

#### ngClass

The `ngClass` directive is used to set the class of an element. The `ngClass` directive is a built-in **Angular** directive that adds or removes one or more CSS classes on an element and is used to set the class of an element.

```html
<div [ngClass]="{'warning': product?.productCode === 'GDN-0011'}">
  <pm-product [product]="product"></pm-product>
</div>
```

## Data Binding and Pipes

**Data binding** is the mechanism for coordinating the behavior of the **HTML** template with the behavior of the component class and often involves passing data.

For example can provide interactivity with the user.

### Property Binding

**Property binding** is a form of **one-way data binding**. It is used to pass data from the component class to the template.

```html
<img [src]='product.imageUrl'>
```

Where [src] is the **HTML** *element property* and `product.imageUrl` is the *Template expression*.

Using interpolation

```html
<img src={{product.imageUrl}}>
```

Or using interpolation as part of the element property

```html
<img src='http://placeholder.com/{{product.imageUrl}}'>
```

> Property Binding is one way from the component to the html

### Handling Events

### One-way Binding

**Event binding** is a form of **one-way data binding**. It is used to pass data from the template to the component class.

```html
<button (click)='toggleImage()'>Toggle Image</button>
```

Where (click) is the **HTML** *element event* and `toggleImage()` is the *Template statement*.

### Two-way Binding

**Two-way binding** is a form of **two-way data binding**. It is used to pass data between the component class and the template.

```html
<input [(ngModel)]='listFilter'>
```

Where [(ngModel)] is the **HTML** *element property* and `listFilter` is the *Template expression*.

> Two-way binding is two way from the component to the html and from the html to the component
>
> *The banana in a box* syntax `[(ngModel)]` is a combination of property binding and event binding.

## Displaying data with binding

### Transforming Data with Pipes

**Pipes** are used to transform data for display. **Angular** provides *built-in pipes* for common data transformations, such as transforming text to *uppercase* or *lowercase*, formatting a *date*, or transforming a number to a *currency* format.

```html
<div>{{product.productName | lowercase}}</div>
<div>{{product.productCode | uppercase}}</div>
<div>{{product.releaseDate | date}}</div>
<div>{{product.price | currency}}</div>
<div>{{product.description | lowercase}}</div>
```

> Note the use of the pipe character `|` to separate the template expression from the pipe name.

### Using Pipes with Parameters

**Pipes** can accept parameters to fine-tune their output. For example, the `date` pipe can accept a format parameter to specify the desired date format.

```html
<div>{{product.releaseDate | date:'shortDate'}}</div>
```

```html
<div>{{ product.price | currency:'EUR':true:'3.2-2' }}</div>
```

### Data Bindidng Checklist

- [x] **Interpolation** is a form of **one-way data binding**. It is used to pass data from the component class to the template. `{{ expression }}`
- [x] **Property binding** is a form of **one-way data binding**. It is used to pass data from the component class to the template. `[target]="expression"`
- [x] **Event binding** is a form of **one-way data binding**. It is used to pass data from the template to the component class. `(target)="statement"`
- [x] **Two-way binding** is a form of **two-way data binding**. It is used to pass data between the component class and the template. `[(target)]="expression"`

### Data binding takaways

- [x] When using ngModel with a two-way binding, you must import the `FormsModule` from `@angular/forms` and add it to the `imports` array of the `@NgModule` decorator.
And use the banana in a box syntax `[(ngModel)]` to bind the `ngModel` directive to the `listFilter` property.

```typescript
import { FormsModule } from '@angular/forms';

@NgModule({
  imports: [
    FormsModule
  ]
})
```

```html
<input [(ngModel)]='listFilter'>
```

- [X] Pipilines can be used to display data in a more user friendly format

```html
<div>{{product.price | currency:'USD':true:'3.2-2' | lowercase }}</div>
```

Pipe parameters must be separated by a colon `:`

## Components II

### Strong typing

**Strong typing** is a feature of **TypeScript** that allows you to specify the type of data that a variable can hold. This is useful for catching errors at compile time rather than at runtime.

```typescript
let count: number;
count = 5;
```

### Interfaces

**Interfaces** are used to define the structure of an object. They are similar to classes, but they do not provide an implementation of the object. Instead, they only define the structure of the object.

```typescript
export interface IProduct {
  productId: number;
  productName: string;
  productCode: string;
  releaseDate: string;
  price: number;
  description: string;
  starRating: number;
  imageUrl: string;
}
```

> An **interface** is a *specification* identifiying a related set of *properties* and *methods* that an object must support.

There are two types of interfaces:

- [x] **As a type** interfaces define the structure of an object.
- [x] **As a feature set** interfaces define a set of features that a class can implement. Declaring the properties and methods for an specific feature.

### Using Interfaces

```typescript
import { IProduct } from './product';

  products: IProduct[] = [];
```

### Using Interfaces to Describe Functions

```typescript
export interface IProduct {
  productId: number;
  productName: string;
  productCode: string;
  releaseDate: string;
  price: number;
  description: string;
  starRating: number;
  imageUrl: string;
  calculateDiscount(percent: number): number;
}
```

```typescript
export class Product implements IProduct {
  calculateDiscount(percent: number): number {
    return this.price - (this.price * percent / 100);
  }
}
```

## Encapsulating Component Styles

Using `styleUrls` to link to an external style sheet.

```typescript

@Component({
  selector: 'pm-product',
  templateUrl: './product.component.html',
  styleUrls: ['./product.component.css']
})
```

> Styles defined here are **scoped** to this component and do not affect the rest of the application.

Using `styles` to embed the style sheet in the component.

```typescript
@Component({
  selector: 'pm-product',
  templateUrl: './product.component.html',
  styles: [`
    .card {
      margin-bottom: 20px;
    }
  `]
})
```

## Component Lifecycle

A component's lifecycle is the sequence of events that occur from the time Angular instantiates a component until it destroys the component.

### Lifecycle Phases

```mermaid
flowchart LR
A[Create] --> B[Render]
B --> C[Create and render children]
C --> D[Process changes]
D --> E[Destroy]
```

### Lifecycle Hooks

**Lifecycle hooks** are methods that Angular calls at key points in the lifecycle of a component. These methods give you the opportunity to perform additional processing at key moments in the lifecycle.

> **Lyfecicle hooks** are *interfaces* that you can implement to write code when a component *lyfecycle* event occurs.

#### Implementing Lifecycle Hooks

```typescript
import { OnInit } from '@angular/core';
```

#### OnInit

The `OnInit` interface is called after the component is initialized. It is a good place to put initialization logic.

```typescript
export class ProductListComponent implements OnInit {
  ngOnInit(): void {
    console.log('In OnInit');
  }
}
```

#### OnChanges

The `OnChanges` interface is called after a bound input property changes. It is a good place to put logic that reacts to changes in input properties.

```typescript
export class ProductListComponent implements OnChanges {
  ngOnChanges(changes: SimpleChanges): void {
    for (const propName in changes) {
      if (propName === 'listFilter') {
        const changedProp = changes[propName];
        const from = JSON.stringify(changedProp.previousValue);
        const to = JSON.stringify(changedProp.currentValue);
        console.log(`OnChanges: ${propName} changed from ${from} to ${to}`);
      }
    }
  }
}
```

#### OnDestroy

The `OnDestroy` interface is called before Angular destroys the component. It is a good place to put logic that cleans up the component.

```typescript
export class ProductListComponent implements OnDestroy {
  ngOnDestroy(): void {
    console.log('In OnDestroy');
  }
}
```

## Pipes

**Pipes** are used to transform data in a template. They are similar to functions in that they take an input value and return an output value.

```html
<div>{{ product.price | currency:'USD':true:'3.2-2' | lowercase }}</div>
```

### Custom Pipes

```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'convertToSpaces'
})
export class ConvertToSpacesPipe implements PipeTransform {
  transform(value: string, character: string): string {
    return value.replace(character, ' ');
  }
}
```

```html
<div>{{ product.productName | convertToSpaces:'-' }}</div>
```

> **Pipes** are *declarables* that you can use in a *template* to *transform* data.
**Custom Pipes** allows to perform *unique data tranformations*.

### Getter and Setter

**Getters** and **setters** are used to define accessors on an object. They are used to control access to an object's properties.

```typescript
get listFilter(): string {
  return this._listFilter;
}

set listFilter(value: string) {
  this._listFilter = value;
  console.log('In setter:', value);
  this.filteredProducts = this.performFilter(value);
}
```

> **Getters** and **setters** are *accessors* that you can use to *control access* to an object's properties.

```typescript
private _amount: number = 0; // private variable only accessible by getters and setters. By convention is prefixed with _ to indicate that it is private.

get amount(): number {
  return this._amount;
}

set amount(value: number) {
  this._amount = value;
}
```

**getter** is used to return the value of the variable and optionally perform some actions like convert the value to another currency or format the value.

**setter** is used to set the value of the variable and optionally perform some actions like validate the value.

### Filter

**Filter** is used to filter an array based on a condition.

```typescript
filteredProducts: IProduct[];

performFilter(filterBy: string): IProduct[] {
  filterBy = filterBy.toLocaleLowerCase();
  return this.products.filter((product: IProduct) =>
    product.productName.toLocaleLowerCase().indexOf(filterBy) !== -1);
}
```

> **Filter** is a *method* that you can use to *filter* an *array* based on a *condition*.

### arrow function

An arrow function is compact syntax for defining a function.

```typescript
this.products.filter((product: IProduct) =>
  product.productName.toLocaleLowerCase().indexOf(filterBy) !== -1);
```

> **Arrow function** are ussually used to *define* a *function* in a *single line* and when the *function* is *passed* as a *parameter* to another *function*.

#### Component Checklist

- [x] The `interface` keyword is used to define an interface to be sure all variables are typed. After defining the interface, `export` it so it can be used in any other component. Finaly use the `interface` as a data type.
- [x] Built-in **Angular** interfaces are used to define the component's properties.
- [X] `@Component` decorator is used to define the component's metadata. For example to encapsulate the component's styles.
- [x] Import the `Component` decorator from `@angular/core`.
- [x] Add the `@Component` decorator to the component class.
- [x] Lyfecicle hooks are used to perform additional processing at key moments in the lifecycle.
- [x] Custom pipes are used to perform unique data tranformations. Use the `@Pipe` decorator to define the pipe's metadata. For example to define the pipe's name. Import the `Pipe` decorator from `@angular/core`. Add the `@Pipe` decorator to the pipe class.

## Nested Componenets

**Nested components** are components that are defined inside another component.

```html
<pm-products></pm-products>
```

```html
<pm-product-list></pm-product-list>
```

```html
<pm-product-detail></pm-product-detail>
```

> **Nested components** are *components* that are *defined* inside another *component*.

