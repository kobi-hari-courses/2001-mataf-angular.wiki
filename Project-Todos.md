# Final Project - Todos Application
## Description
In this project we will write an application that allows the user to arrange his task list. The user can create lists, each with its own distinct title and color and image. In each list, the user may add todo items. Finally, the user may check an item to mark it as completed.

## Goals
In this project we will practice all the topics we have learned. Specifically:
* Working with statefull services
* Using the router to navigate between pages
* Using Forms to edit objects
* Some advanced CSS layout
* Structuring our application into modules
* Building Components to consume the services

## Steps
### Step 1 - Data Models
In this step we will divide the application into modules and create the data model that we will work with. 
- Create a core module so you can place all models and services in it
- Create a `TodoList` Model that has the following properties: id, caption, descrption, image url and color.
- **Bonus - Instead of an image, you can use material design icons and let the user select an icon**
- Create a `TodoItem` Model that has the follwing properties: id, caption, listId, isCompleted

### Step 2 - Services
In this step we will create a state service which will hold all the data in the application. It will expose all the information as a set of obsrevables. It will expose a set of methods that update the data and trigger a "next" event on all the relevant observables.
- Create a `StateService` that holds a list of `TodoList` and another list of `TodoItem`.
    - Hold the data privately - do not expose it out
    - Hold a private `BehaviorSubject` of each list.
    - Create methods that expose the lists as observables
    - Create methods that expose an observable of `TodoItem` list of specific `TodoList`. ** Use operators to create this observable **
    - Create other query methods that return observables using operators: `getTodoList(id)`, `getTodoItem(id)`
    - Create methods that modify the data. Note that these methods should cause the observables to notify an event
        - `AddList(caption, description, color, icon): Promise<number>` - returns the id of the newly created list
        - `ModifyList(list: TodoList): Promise<void>` - modifies the information of the list 
        - `AddTodoItem(listId, caption): Promise<number>` - adds a new TodoItem and returns the id of the newly created item
        - `MarkAsCompleted(itemId): Promise<void>` - modifies the item so that it is marked as completed
    - ** Bonus ** - Maintain immutable data - so instead of modifying the data, generate a copy of it with the proper change

### Step 3 - Main App layout and routing
In this step we will create the main application layout and navigation. We will create all the components, and configure the router. We will also create a navigation toolbar and draw the main layout of the application.
    - Configure the router so that you have the following pages and create a component for each route
        - /home - Showing the name of the application, name of the developer, Todays date, The total number of todo items, and the total number of uncompleted todo items.
        - /lists - Showing the collection of lists that you have
        - /lists/:id - Showing the list description, icon and items in this list
        - /lists/:id/edit - Showing a form that allows you to modify the list title, description, color and icon
        - /items - Showing a list of all the uncompleted todo items in the application from all lists together
        - make sure the application redirects to /home from the empty url
        - Also add a component and route for all illegal paths showing a nice error message
    - Create a navigation toolbar component with the following links
        - Home
        - Lists
        - Items
    - Use CSS to layout the toolbar and the main area so that they nicely fit the entire page and look nicely

### Step 4 - Edit List
In this step we will implement the edit list view. This view is actually used for 2 purposes. To add a new list, or to modify an existing one. This view gets a list-id parameter in the url, so if the id is -1, it will mean that we are working on a new list. If it is above 0, it means that we are working on an existing list.
- Use the activated route to create an observable that holds the current `TodoList` according to the url
- Create a `FromGroup` that contains `FormControl`s for all the properties you would like to allow modifying (caption, description, color, and icon)
- Subscribe to the observable, and on next event, reset the form with the `TodoList` data. Make sure to handle the case where the data is undefined (when the id is -1)
- Draw the component itself, connect the form to the `FormGroup` and `FormControl`s. 
- Add validation so that the form is not valid until all fields are filled. Make all fields required.
- Add validation so that the description contains at least 30 characters and at least 10 words.
- Present a "Save" button that is only enabled when the form is enabled
- Present a red border around each field that is invalid
- The colors should be picked from a list using a `<select>`
- ** Bonus ** present the color names in the list, using the actual color.
- Finally implement the save action so that:
    - It only runs if the form is valid
    - It decides if to call `addList` or `UpdateList` according to the id. 
    - 

### Step 5 - Lists Page
    - Show all the `TodoList` items. 
    - Present each list using it's caption and color 
    - Allow the user to click on it to navigate to the /list/:id
    - Create a Guard, that if there are no lists to present, automatically navigates to /list/-1/edit

### Step 6 - View List page
    - Get the list id from the url 
    - Use operators to create an observable of TodoList
    - Use operators to create another observable of `TodoItem[]`s that belong to the list
    - Present the caption, description, image
    - The caption should be in the color of the list
    - Present all the items
    - Show an `<input type="text">` element under the list of items. This time, do not use reactive forms.
