* Imports the react library.

* Imports the UseEffect and UseState hook.

* Imports the App.css file.

* Imports the search icon.

* Imports the MovieCard jsx file which is the reusable movie card component.

### 📄 src/App.js
```javascript
1      import React from 'react';
2      import { useEffect, useState } from 'react';
3      import './App.css';
4      import searchIcon from './search.svg';
5      import MovieCard from './MovieCard';
6      
```
***

* The api url that is used to access data from the api with the key. This url is used from within the component to fetch data.

### 📄 src/App.js
```javascript
7      const API_URL = 'https://www.omdbapi.com/?i=tt3896198&apikey=6872dc01';
8      
```
***

* Static data that is used for testing. This data is extracted from the api.

### 📄 src/App.js
```javascript
10     const movie1 = {
11         "Title": "Amazing Spiderman Syndrome",
12         "Year": "2012",
13         "imdbID": "tt2586634",
14         "Type": "movie",
15         "Poster": "N/A"
16     }
```
***
* Functional component named App.

### 📄 src/App.js
```javascript
19     const App = () => {
```
***

* Use State hook.

* There are 2 useState hooks used in this project.

### 📄 src/App.js
```javascript
20     
21         const [movies, setMovies] = useState([]);
```
***

* Use State hook.

* There are 2 useState hooks used in this project. This function implements the fetch api to access the data. It first makes the call.

* The  function implements the fetch api to access the data. It first makes the call.

* This method accepts a string parameter which is the movie name that is concatenated to the Url.

* Waits for a response and captures it in the 'data' constant in Json format.

*  sets the initial state and fetches the movie data from the Api.

### 📄 src/App.js
```javascript
23         const searchMovies = async (title) => {
24             const response = await fetch(`${API_URL}&s=${title}`); // calling the API
25             const data = await response.json();
26             // console.log(data.Search);
27             setMovies(data.Search);
28         }
```
***

* This div is the root container that holds all the elements.

* Header of the page that is displayed at the top.

### 📄 src/App.js
```javascript
33         return (
34             <div className='app'>
35                 <h1>Movies</h1>
36     
```
***

* This code block here calls the described earlier.

* This" " is an if statement that checks if the length is greater than 0. If it evaluates to true then the movie card is rendered on the screen.

* Else block of the if statement. If the condition evaluates to false then this block of code  is triggered.

* The  function allows to map over an array and obtain single movie object in each iteration of the callback function.

* This allows to dynamically loop over movies array that is fetched from an Api. Each individual object is dynamically passed as a prop to movie card.

* Card card component is called on line 56.

### 📄 src/App.js
```javascript
49                 {
50                     movies?.length > 0
51                         ? (
52                             <div className='container'>
53                                 {/* <MovieCard movie={movies[0]}/> */}
54                                 {
55                                     movies.map((movie) => (
56                                         <MovieCard movie={movie} />
57                                     ))
58                                 }
59                             </div>
60                         ) : (
61                             <div className='empty'>
62                                 <h2>No movies found</h2>
63                             </div>
64                         )
65                 }
66     
67             </div>
68         );
69     }
```
***

* The second useState hook is used for the search functionality.

* The initial state of the hook is empty because the value is passed to it from the input field.

### 📄 src/App.js
```javascript
22         const [searchTerm, setSearchTerm] = useState('');
```
***

* The input field on line 38 that takes in string values from the user.

* The value is saved in the variable searchTerm on line 40.

* onChange event sets the value for the useState hook. This data is used as an argument to set the state value.

### 📄 src/App.js
```javascript
37                 <div className='search'>
38                     <input
39                         placeholder='Search movies here'
40                         value= {searchTerm}
41                         onChange={(e) => setSearchTerm(e.target.value)}
42                     />
43                     <img
44                         src={searchIcon}
45                         alt="Search"
46                         onClick={() => searchMovies(searchTerm)}
47                     />
48                 </div>
```
***

* The image tag is the magnifying glass that is to the right of the input field.

* The on click event is used because it is also used as a button.

* event uses the  dynamic state. This changes the state as the button is clicked.

### 📄 src/App.js
```javascript
43                     <img
44                         src={searchIcon}
45                         alt="Search"
46                         onClick={() => searchMovies(searchTerm)}
47                     />
```
***

* The useEffect hook that accepts a callback function and an empty array. This hook sets the initial state when the page is refreshed.

### 📄 src/App.js
```javascript
30         useEffect(() => {
31             searchMovies('Avengers');
32         }, []);
```
***


