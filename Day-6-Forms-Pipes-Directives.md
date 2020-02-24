## Day 6 - Reactive Forms, Pipes and Element Directives
### Projects:
|     |     |
| --- | --- |
| [fun-with-forms](https://github.com/kobi2294/Course-012020-Mataf-Angular/tree/master/Day%2006/fun-with-forms) | Reactive Forms, Validation and object construction |
| [fun-with-pipes](https://github.com/kobi2294/Course-012020-Mataf-Angular/tree/master/Day%2006/fun-with-pipes) | Using the Built in pipes and creating custom pipes |
| [fun-with-directives](https://github.com/kobi2294/Course-012020-Mataf-Angular/tree/master/Day%2006/fun-with-directives) | Building custom element directives |

### Introduction to Reactive Forms
* We have seen how to start using angular reactive forms by incorporating `FormsModule` and `ReactiveFormsModule` and adding the `novalidate` directive to the container form
* We have constructed instances of `FormControl` to manage specific fields
* We have connected the input elements to the managing `FormControl` using the `[FormControl]` directive
* We have grouped the form controls into a single `FormGroup` and used its method and properties to collectively manage all the form controls together
* We have used the css classes `ng-valid`, `ng-invalid`, `ng-touched`, `ng-dirty` to highlight invalid fields. 
* We have used the `valid` and `invalid` properties of the form group to control the ability to submit the data
* We have used the `.value` property to get the value of a form control, or a complete object.
* We have used the `.errors` property to present error information to the user
* We have seen how to create nested objects using a nested `FormGroup`
* We have seen how to create a nested array using `FormArray`
* We have seen how to create custom validators and custom async validators

### Introduction to Pipes
* We talked about what is a pipe and how it is used to affect binding results
* We saw the `date` pipe and how to use it and pass parameters to it
* We saw how to create custom pipes
* We talked about **pure** pipes and what is special about them when it comes to performance

### Introcution to Element Directives
* We talked about what is a directive and how it works internaly
* We talked about `ElementRef` and how to pass it to the directive and use it to change the properties of the host
* We talked about the Renderer and why it is needed
* We talked about how to use `HostBinding` to affect the host properties
* We talked about `HostListerner` and how to use it to register to host events
* We talked about how to pass event data to `HostListener` functions
* We talked about how to pass inputs to the directives
* We talked about how to use the shortcut syntax for inputs that have the same name as the directive
* We talked about the `selector` property and the fact that we can use any CSS selector to select the directive