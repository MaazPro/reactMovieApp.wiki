
* This is a separate file that hold the react movie component.

* Imports the react library.

* Reusable functional component that displays the movie card.

* The component takes in a movie prop as argument.

* The prop is de-structured by using curly braces in order to target the value using the movie reference object instead of adding props.movie.name.

* The div with the  name of "movie" is the wrapper div that hold all the elements in the card.

* This div holds the p tag element that displays the movie year from the movie object.

* On line 10 the div holds the image element that displays the movie poster/image.

* !== 'N/A' if statement that displays the movie image if the movie poster's value is not equivalent to "N/A". This value is provided by the api.

*  If the image is not available a place holder image is displayed in its place. Otherwise only the movie title is displayed.

* The div tag on line 16 holds the span element which displays the movie type. Another element is the h3 tag which displays movie title.

![image](https://user-images.githubusercontent.com/32775876/233865775-eafdfc29-cbf2-4f8b-89c8-27e37e79f0c8.png)

***