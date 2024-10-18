### 18/10/2024

We started the lesson by reviewing Tuesday. Danny briefly explained the difference between impure and pure functions. In JavaScript, functions can be divided into pure and impure functions based on how they interact with their input and environment.

### Impure function example

```JS
function add(a, b) {
  return a + b;
}
```

### impure functions

* It can return different results for the same input (for example, if it depends on an external source like time or a random generator).

* It can affect external states, such as modifying a global variable, writing to a file, or sending data to an API.

### Pure functions example

```JS
let counter = 0;

function incrementCounter() {
  counter++;
  return counter;
}
```

### Pure functions 

* It always returns the same output for the same input.
* The function does not change anything outside itself. This means it does not alter variables, objects, or data outside the function (such as modifying a global variable or changing an object passed as an argument).

# Modules 

In JavaScript, modules are essential for organizing code into manageable, reusable pieces. They help developers to write cleaner and more maintainable code by separating functionality into different files. This separation allows teams to work on different parts of a project simultaneously without interfering with each other's code.

Modules provide two main features: **exporting** and **importing**.

### Exporting 
This feature allows you to specify which functions, objects, or variables from a module should be accessible to other modules. You can choose to export items individually or as a grouped collection. This way, you control what parts of your code can be used elsewhere, which enhances encapsulation and reduces potential conflicts. 

```JS
function myFunction() {
    console.log('This is my function!');
}

export { myFunction }
```

### Importing 

Once you have exported items from a module, you can import them into another module. This is how you bring the functionality you need into your code. You can import specific items or everything from a module.

```JS
import { myFunction } from './myModule.js';

```

By using modules effectively, you can keep your code organized, reduce naming conflicts, and improve maintainability. This modular approach also allows you to easily share code between projects or with other developers, making collaboration more straightforward. Overall, mastering modules is a crucial skill for any JavaScript developer.


## Choosing a dataset

After completing both the [namedExport](https://github.com/cmda-tt/course-24-25/tree/main/week-1/Exercises/NamedExports) and [dataFetch](https://github.com/cmda-tt/course-24-25/tree/main/week-1/Exercises/dataFetch) assignments, we began searching for a dataset that we might want to use for the project. However, there are certain requirements that need to be met:



* The dataset is somewhat dynamic
* The dataset supports query parameters and filtering options
* The dataset contains a reasonably large amount of data 
* The dataset is in a common format (e.g., .json)
* The dataset will remain accessible for the duration of the project



