# Exercise 2 - Movies Browser
## Description
Write an angular application that presents a list of movies, allows you to select a single movie, and see its details

## Motivation
Practice Dependency Injection and promises

## Steps
### Step 1 - Services and Models
Create a Movie model and a service that serves the data (data-service)
- The Model model should have a movie caption, poster, and description
- The service should have 2 methods:
    - `getAll(): Promise<string[]>` - returns the names of all movies
    - `getDetails(caption: string): Promise<Movie>` - returns a specific movie object
- Make sure the methods have a delay of a few seconds before returning results

### Step 2 - UI
Create UI to present the list of movies
- Create a `movies-list` component
- Inject the service into the component
- Read the data from the service
- Present the list of names

### Step 3 - Selection
Add state to the service - a property that has the current selected movie
- Add a `setSelectedMovie` method that modifies the currently selected movie caption
- Add an event emitter: `selectedChanged` that notifies when the selected movie changes and passes the current caption

### Step 4 - Add UI for selection
- movies-list should trigger `setSelectedMovie` on click
- movies-list should subscribe to the event and present the currently selected movie
- Add a movie-details component
- Subscribe to event and read the currently selected movie
- Present the details

