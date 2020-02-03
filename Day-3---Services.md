## Day 3 - Services, Dependency Injection and async development
### Projects:
|     |     |
| --- | --- |
| [fun-with-di](https://github.com/kobi2294/Mataf/tree/master/Day%2003/fun-with-di) | Angular Dependency Injection | 
| [fun-with-promises](https://github.com/kobi2294/Mataf/tree/master/Day%2003/fun-with-promises) | Creation and usage of Promises, `async` - `await` |
| [movies-browser-ex2](https://github.com/kobi2294/Mataf/tree/master/Day%2003/movies-browser-ex2) | The sulution for [Exercise 2](https://github.com/kobi2294/Mataf/wiki/Exercise-2---Movies-Browser) |
| [fun-with-rxjs](https://github.com/kobi2294/Mataf/tree/master/Day%2003/fun-with-rxjs) | Introduction to Observables, Subjects, And Reactive X |

### Introduction to Dependency Injection 
* We talked about the motivation to use a dependency injection infrastructure
* We saw how to create a service - an object encapsulating a bit of logic and perhaps data
* We defined the terms:
    * **Injection request** - A consumer that asks for a dependency (service) in the constructor
    * **Injector** - An object responsible for resolving (providing, injecting) the injection request
    * **Provider** - The algorithm, or logic, used to resolve the injected object
* We saw how to define injecter and provider using the `providers` property of a Module, or Component
* We understood the effect of defining a component as injector, and how to use the component hierarchy as injector hierarchy
* We saw that we can not use an interface as injection request and used an abstract class instead
* We saw how to define a provider that used another class instead of the requested class
* Finally, we saw how to define a service as Injectable so it can also consume dependencies

### Introduction to Promises and Async Development
* We defined a promise as an object that tells us if an action that takes time has completed, and what is the result
* We saw that we can not "pull" that information, but rather have to use the `.then` and `.catch` methods and provide callbacks that will be called when the promise completes
* We saw how to create a promise using the `Promise Constructor`.
* We understood what `async` and `await` keywords do and how do they affect the compilation
* We understood that the `.then` method, and the `async` keywords, also create promises, out of other promises
* We saw how to ue `Promise.resolve` to create a promise that is already completed when it is created
* We saw how to use `Promise.all` to group promises together and wrap them in a single promise that returns all the results from all the promises



### Homework

Good Luck :-)

### Next week, we will

