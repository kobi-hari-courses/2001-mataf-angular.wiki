# Exercise 3 - Movies Browser - Reactive
## Description
Write an angular application that presents a list of movies, allows you to select a single movie, and see its details. This time - do it using RxJS!

## Motivation
Improve skills in Dependency Injection, Promises and Reactive X

## Steps
### Step 1 - Services and Models
Create a Movie model and a service that serves the data (data-service)
- The Model model should have a movie caption, poster, and description
- You should write 2 services
    - DataService: with methods that allow you to get a list of movie names and movie details
         - getMovieTitles() : Promise<string[]>
         - getMovieDetails(title: string): Promise<Movie>
    - StateService: Manages the "selected" movie
         - getSelectedMovie(): Observable<string> (the selected movie title)
         - setSelectedMovie(title: string) (sets the current selected movie)

### Step 2 - UI
Create UI to present the list of movies
- Create a `movies-list` component
- Inject the service into the component
- Read the data from the service
- Present the list of names

### Step 3 - Selection
- movies-list should trigger `setSelectedMovie` on click
- movies-list should mark in color the current selected movie
- Add a movie-details component
- Present the details of the current selected movie

