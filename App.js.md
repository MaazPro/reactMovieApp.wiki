* Imports the react library.

* Imports the UseEffect and UseState hook.

* Imports the App.css file.

* Imports the search icon.

* Imports the MovieCard jsx file which is the reusable movie card component.

`1      import React from 'react';`

`2      import { useEffect, useState } from 'react';`

`3      import './App.css';

4      import searchIcon from './search.svg';

5      import MovieCard from './MovieCard';`

1      import React from 'react';
2      import { useEffect, useState } from 'react';

6      




***

* The api url that is used to access data from the api with the key. This url is used from within the component to fetch data.

![image](https://user-images.githubusercontent.com/32775876/233740306-5632735a-24b9-4ba4-9715-b41d711399f3.png)

***

* Static data that is used for testing. This data is extracted from the api.

![image](https://user-images.githubusercontent.com/32775876/233740703-d3eabb7d-0e2b-42ef-8c46-829f3591e4b3.png)

***
* Functional component named App.

![image](https://user-images.githubusercontent.com/32775876/233740798-dd11957d-ecc0-4a33-8b37-ba36124f2fd8.png)


***

* Use State hook.

* There are 2 useState hooks used in this project.

![image](https://user-images.githubusercontent.com/32775876/233865299-eb52c731-565d-4dfe-8ed9-83094454bfeb.png)


***

* Use State hook.

* There are 2 useState hooks used in this project. This function implements the fetch api to access the data. It first makes the call.

* The  function implements the fetch api to access the data. It first makes the call.

* This method accepts a string parameter which is the movie name that is concatenated to the Url.

* Waits for a response and captures it in the 'data' constant in Json format.

*  sets the initial state and fetches the movie data from the Api.

![image](https://user-images.githubusercontent.com/32775876/233865351-90da84c9-7f3e-4ee4-8698-b4b67a28f9da.png)


***
* This div is the root container that holds all the elements.

* Header of the page that is displayed at the top.

![image](https://user-images.githubusercontent.com/32775876/233865411-4c4a89a2-c6c4-4bd2-879d-4a59aef2ed8c.png)

***

* This code block here calls the described earlier.

* This" " is an if statement that checks if the length is greater than 0. If it evaluates to true then the movie card is rendered on the screen.

* Else block of the if statement. If the condition evaluates to false then this block of code  is triggered.

* The  function allows to map over an array and obtain single movie object in each iteration of the callback function.

* This allows to dynamically loop over movies array that is fetched from an Api. Each individual object is dynamically passed as a prop to movie card.

* Card card component is called on line 56.

![image](https://user-images.githubusercontent.com/32775876/233865908-460fed5f-bfea-4a13-93c7-b24abf0b3e36.png)

***

* The second useState hook is used for the search functionality.

* The initial state of the hook is empty because the value is passed to it from the input field.

![image](https://user-images.githubusercontent.com/32775876/233865944-5ab65763-a3c9-482f-9bf0-5d648159cc2a.png)

***

* The input field on line 38 that takes in string values from the user.

* The value is saved in the variable searchTerm on line 40.

* onChange event sets the value for the useState hook. This data is used as an argument to set the state value.

![image](https://user-images.githubusercontent.com/32775876/233866001-b07ad812-25c4-45f4-b003-17f02215acc2.png)

***

* The image tag is the magnifying glass that is to the right of the input field.

* The on click event is used because it is also used as a button.

* event uses the  dynamic state. This changes the state as the button is clicked.

![image](https://user-images.githubusercontent.com/32775876/233866137-c1ee9b30-b242-4104-bea6-de5d50ec07d7.png)

***

* The useEffect hook that accepts a callback function and an empty array. This hook sets the initial state when the page is refreshed.

![image](https://user-images.githubusercontent.com/32775876/233866167-593afe6e-2bdf-4dc4-84b5-01e74034f394.png)

***


