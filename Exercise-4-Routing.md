# Exercise 4 - Song Lyrics Browser - Routing
## Description
In this exercise we will write an Angular application that presents the lyrics of a song. We can find the song by name or by genere. We will use the router to allow us to navigate songs and generes

## Steps
### Step 1 - Services and Models
- Create a core module so you can place all models and services in it
- Create a `Song` Model that has the following properties: 
    - `caption: string`
    - `generes: string[]`
    - `lyrics: string`
- Create an `all-songs` file with a list of songs - some data that you pick from the web
- Create a `DataService` that allows the following queries:
    - `getAllGeneres(): Promise<string[]>` - returns a list of all used generes (collects them from the songs)
    - `getAllSongs(): Promise<string[]>` - returns a list of all songs in the db - titles only
    - `getSongsOfGenere(genere: string)` - returns all the songs of the genere
    - `getLyrics(song: string)` - returns the lyrics of the song - by title
### Step 2 - UI
- Create the following components:
    - `genres-list` - presents all the generes and allow to click one and navigate to `songs-of-genere`
    - `songs-of-genre` - presents a single genere and the songs of that genere, allows to click one song and navigate to `song-lyrics`
    - `songs-list` - presents all the songs in the db, allows to click one and navigate to `song-lyrics`
    - `song-lyrics` - presents the title of the song and its lyrics
- Create a navigation bar in `app.component` with two options
    - `Genres` - takes you to `generes-list` but is also "selected" when you are in `songs-of-genre`
    - `Songs` - takes you to `songs-list` but is also "selected" when you are in `song-lyrics`
- Configure the router so that you have a path for each component. **Use genere titles and song titles as route parameters (not index or id)**
- Make sure you use RxJS to present data in components that have parameters!
    - 
