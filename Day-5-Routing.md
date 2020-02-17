## Day 5 - Routing
### Projects:
|     |     |
| --- | --- |
| [fun-with-routing](https://github.com/kobi2294/Course-012020-Mataf-Angular/tree/master/Day%2005/fun-with-routing) | Demonstrates how to manually set up a router and creates client-side links  |
| [movies-app](https://github.com/kobi2294/Course-012020-Mataf-Angular/tree/master/Day%2005/movies-app) | A routrer based data browsing application showing parameters, guards, and other router features |

### Introduction to routing
* How to use the router by importing the router module
* How to configure the router using `RouterModule.forRoot`
* We created a navigation bar using the `RouterLink` directive instead of `href`
* We saw how to mark the current page in the nav bar by using the `RouterLinkActive` directive and some CSS
* We saw how to divide our app into modules, specifically how to create a routing module to encapsulate navigation logic

### Advanced routing
* We saw how to pass parameters to a routed component
* We saw how to use RxJS to create a component that responds to parameters change
* We saw how to create a guard that communicates with the authentication service to prevent entering a page without login in first
* We saw how to make the guard and authentication service, play together to allow redirecting to the desired page after login

### Class Exercise 4 - Songs and Lyrics
* See details of exercise here: [Exercise 4 - Songs and Lyrics Browser](https://github.com/kobi2294/Course-012020-Mataf-Angular/wiki/Exercise-4-Routing)
* See solution here: [lyrics-ex4](https://github.com/kobi2294/Course-012020-Mataf-Angular/tree/master/Day%2005/lyrics-ex4)

### Homework
* Continue the **Pop Quiz** application. Now let's add a router
    - Add a router. The router will control the main area - that shows the current question or the **done** message. 
    - The supported addresses are: 
        - `question/:id` - to show question number `id`
        - `done` - to show the `quiz-done` component
    - Now we do not have to have a big `*ngIf` in the app component to control which component is presented in the main area
    - However, in our application, the user can not just navigate freely. At any specific time, there is only one legal route. For example, When the user finished answering question 2, the only legal path is `question/3`, and when he has completed answering all the questions, the only legal path is `done`. 
    - Add to the service that controls the quiz, a method that returns the current legal path according to the current state - as an `Observable<string>`
    - Make sure the service automatically routes to the correct path any time the only legal route changes.
    - Add a guard that does not allow the user to enter any other url, and if the user tries, redirects to the currect route

### Next week, we will...
* Learn about reactive forms - and how to get and validate user input
* Learn about custom directives and how to write them ourselves
