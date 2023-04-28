* This resets the default value of the margin, border and box-sizing properties.

* The box-sizing property allows to define how the dimensions of an element are calculated, taking into account its padding and border.

* The border-box value for box-sizing makes sure that the total width and height of an element include its content, padding, and border.
### Default properties
```css
3      
4      * {
5        margin: 0;
6        border: 0;
7        box-sizing: border-box;
8      }
```
***

* The :root pseudo-class targets the root html element of the document. This is wrapper div that holds all the html elements.

* --font-roboto and --font-raleway are defined as variables with the values "Roboto Slab", serif and "Raleway", sans-serif which can be used throughout the document.
### :root
```css
9      
10     :root {
11       --font-roboto: "Roboto Slab", serif;
12       --font-raleway: "Raleway", sans-serif;
13     }
14     
```
***

* This targetted element "body" sets the font-family and background-color properties for the body element.

* The font-family property is set to var(--font-roboto), which is a CSS variable that holds the value "Roboto Slab", serif.
This means that the body element will have the Roboto Slab font family applied to it.

* The background-color property is set to #212426, which is a dark gray color value. This will set the background color of the body element to a dark gray color.
### body tag
```css
15     body {
16       font-family: var(--font-roboto);
17       background-color: #212426;
18     }
```
***

* The .app element with a flex layout and centers and stacks its content, making it more responsive and visually appealing.

* The padding property is set to 4rem, which means that the .app element will have a 4-rem padding on all sides, providing spacing between the content and the edges of the element.

* The display property is set to flex, the .app element will use the flexbox layout model. This allows for flexible and responsive layout designs, where items can be positioned and resized according to the available space.

* The justify-content property is set to center, which centers the flex items along the horizontal axis within the .app element.

* The align-items property is set to center, which centers the flex items along the vertical axis within the .app element.

* The flex-direction property is set to column, which means that the flex items will be stacked vertically within the .app element, as opposed to horizontally.

* By using the display: flex and other flex properties, this CSS code snippet creates a flexible and responsive layout for the .app element, making it easy to center and stack content vertically within the element.
### .app class
```css
20     .app {
21       padding: 4rem;
22     
23       display: flex;
24       justify-content: center;
25       align-items: center;
26       flex-direction: column;
27     }
28     
```
***

* The font size of the h1 tag is set to 3rem.

* The property value pair letter-spacing: 0.9px; sets the letter-spacing property to 0.9 pixels.
This means that there will be an additional space of 0.9 pixels between each character of the text element that this style is applied to.

* The background property to a linear gradient that creates a fading effect from one color to transparent. The linear-gradient function is used to create a gradient that transitions from one color to another. It takes two parameters: the direction of the gradient (in degrees or keywords) and the color stops.

* The value 90deg specifies that the gradient is vertical, with the top of the element being the starting point, and the rgba() color function is used to specify the colors at each stop of the gradient.

* The first rgba(249, 211, 180, 1) value is the starting color, and it represents an opaque shade of light brown with an RGB value of (249, 211, 180). The 1 value is the opacity, which ranges from 0 to 1.

* The second rgba(249, 211, 180, 0) value is the ending color and represents a fully transparent shade of light brown with the same RGB value. The 0 value represents 0% opacity, meaning it will fully fade out to transparency.

* The property value pIR background-clip: text; sets the background clip property to text, which means that the background color is applied only to the text itself, instead of the entire element box. This allows the gradient background color to be seen only where the text is present.

* webkit-background-clip: text; is a vendor prefix used for webkit-based browsers, such as Chrome and Safari, to ensure compatibility with those browsers.

* webkit-text-fill-color: transparent; is another webkit-based property that sets the color of the text to transparent so that it becomes invisible, revealing the gradient background color beneath it.

* width: fit-content; sets the width of the h1 element to the minimum width required to fit the content of the element. This ensures that the gradient background color is applied only to the width of the text and not the entire element.
### h1 tag
```css
29     h1 {
30       font-size: 3rem;
31       letter-spacing: 0.9px;
32       background: linear-gradient(
33         90deg,
34         rgba(249, 211, 180, 1) 0%,
35         rgba(249, 211, 180, 0) 100%
36       );
37       background-clip: text;
38       -webkit-background-clip: text;
39       -webkit-text-fill-color: transparent;
40       width: fit-content;
41     }
```
***

* This targets the search div. It sets its width to 71% of the screen size.

* The following attribute margin: 4rem 0 2rem; sets the top margin to 4rem, the bottom margin to 2rem, and the left and right margins to 0.

* The display: flex; attribute sets the display property to flex, which enables flexbox layout for the element.

* The attribute align-items: center; centers the child elements vertically within the flex container.

* The property justify-content: center; centers the child elements horizontally within the flex container.

* The property padding sets the spacing for within the element to 1.5rem from the top and bottom. And 1.75rem from the left and right.

* The border-radius attribute allows to curve the border of the element to 3rem. This gives it a clean round look.

* The background color is set to the hex value of '#1f2123' which is appears as dark grey color.

* -webkit-box-shadow is a CSS property that adds a shadow effect to an element. It is a vendor-specific prefix for webkit-based browsers, such as Safari and Chrome.

* box-shadow is a CSS property that adds a shadow effect to an element. It works similarly to -webkit-box-shadow, but without the vendor-specific prefix.
### .search class
```css
43     .search {
44       width: 71%;
45       margin: 4rem 0 2rem;
46     
47       display: flex;
48       align-items: center;
49       justify-content: center;
50     
51       padding: 1.5rem 1.75rem;
52       border-radius: 3rem;
53       background: #1f2123;
54       -webkit-box-shadow: 5px 5px 7px #1c1d1f, -5px -5px 7px #222527;
55       box-shadow: 5px 5px 7px #1c1d1f, -5px -5px 7px #222527;
56     }
```
***

* This is targetting the embeded input element inside of the search div. flex: 1 is being applied to the input element within the .search class, which means that the input element will grow and shrink to fill the available horizontal space within the .search element.

* The css attribute border: none removes the border.

* It sets the font size of the text inside of the input element ot 1.5rem.

* The font-family is set to the variable of --font-raleway which was defined earlier in the project.

* The css property font-weight: 500 is being used to set the font weight to a value between normal and bold, creating a medium weight for the text.

* The padding to the right of the element is 1rem.

* outline: none is being used to remove the default outline that appears when an element is focused using the keyboard or other input method.

* The color of the font is set to the hex value of #a1a1a1.

* The backgroud color is set to the hex value of #1f2123.
###input element
```css
58     .search input {
59       flex: 1;
60       border: none;
61       font-size: 1.5rem;
62       font-family: var(--font-raleway);
63       font-weight: 500;
64       padding-right: 1rem;
65     
66       outline: none;
67       color: #a1a1a1;
68       background: #1f2123;
69     }
```
***

* This class target the image. The width and height of the image is set to 35px.

* The cursor property allows the mouse to change to a pointer when it hovers over the image.
### image element
```css
71     .search img {
72       width: 35px;
73       height: 35px;
74       cursor: pointer;
75     }
76     
```
***

* This target the class name of empty.

* width: 100%; sets the width of the element to 100% of its container, making it take up the full width of the available space.

* margin-top: 3rem; adds a margin of 3 rem (which is 3 times the font size) to the top of the element, creating some vertical space between it and other elements on the page.

* display: flex; sets the display property to flex, making the element a flex container.

* justify-content: center; centers the child elements horizontally within the container.

* align-items: center; centers the child elements vertically within the container.
### .empty class
```css
92     .empty {
93       width: 100%;
94       margin-top: 3rem;
95     
96       display: flex;
97       justify-content: center;
98       align-items: center;
99     }
100    
```   
***

* This targets the h2 element embeded inside the div with the class name of empty.

* The font size is 1.25rem.

* The font-family is set to the variable of --font-raleway which was defined earlier in the project.
### h1 tag embedded in empty class
```css
101    .empty h2 {
102      font-size: 1.25rem;
103      color: #f9d3b4;
104      font-family: var(--font-raleway);
105    }
106    
```
***

* This targets the div with the class name of container.

* width: 100%; sets the width of the element to 100% of its container, making it take up the full width of the available space.

* margin-top: 3rem; adds a margin of 3 rem (which is 3 times the font size) to the top of the element, creating some vertical space between it and other elements on the page.

* display: flex; sets the display property to flex, making the element a flex container.

* justify-content: center; centers the child elements horizontally within the container.

* align-items: center; centers the child elements vertically within the container.

* flex-wrap: wrap; allows the child elements to wrap to the next line if there is not enough horizontal space.
### container class
```css
107    .container {
108      width: 100%;
109      margin-top: 3rem;
110    
111      display: flex;
112      justify-content: center;
113      align-items: center;
114      flex-wrap: wrap;
115    }
```
***

* width: 310px: Sets the width of the element to 310 pixels.

* height: 460px: Sets the height of the element to 460 pixels.

* margin: 1.5rem: Sets the margin around the element to 1.5rem (which is a shorthand for top, right, bottom, and left margins).

* position: relative: Sets the position of the element to be relative to its parent element.

* border-radius: 12px: Sets the radius of the element's corners to 12 pixels, giving it a rounded appearance.

* overflow: hidden: Hides any content that overflows the element's boundaries.

* border: none: Removes any borders around the element.

* transition: all 0.4s cubic-bezier(0.175, 0.885, 0, 1): Specifies the property that will be transitioned (all) over a duration of 0.4 seconds using a cubic-bezier timing function.

* box-shadow: 0px 13px 10px -7px rgba(0, 0, 0, 0.1): Adds a box shadow to the element, with a horizontal offset of 0 pixels, a vertical offset of 13 pixels, a blur radius of 10 pixels, a spread radius of -7 pixels, and a color of rgba(0, 0, 0, 0.1). This gives the element a subtle drop shadow effect.
### .movie class
```css
117    .movie {
118      width: 310px;
119      height: 460px;
120      margin: 1.5rem;
121    
122      position: relative;
123      border-radius: 12px;
124      overflow: hidden;
125      border: none;
126    
127      transition: all 0.4s cubic-bezier(0.175, 0.885, 0, 1);
128      box-shadow: 0px 13px 10px -7px rgba(0, 0, 0, 0.1);
129    }
130    
``` 
***

* This CSS rule selects the first div element within an element with the class of movie and applies the six attributes listed in the block.

* position: absolute;: Positions the element relative to its closest positioned ancestor, which in this case is the .movie container that has position: relative set in a previous rule.

* padding: 16px;: Adds 16 pixels of padding on all sides of the element's content.

* width: 100%;: Sets the element's width to 100% of its container.

* opacity: 0;: Makes the element fully transparent.

* top: 0;: Positions the element at the top of its container.

* color: #f9d3b4;: Sets the text color of the element to a light peach color.
### div:nth-of-type(1)
```css
131    .movie div:nth-of-type(1) {
132      position: absolute;
133      padding: 16px;
134      width: 100%;
135      opacity: 0;
136      top: 0;
137      color: #f9d3b4;
138    }
139    
```
***

* The block of code adds the hover effects to the .movie element when a user hovers over it with their mouse.

* box-shadow: 0px 30px 18px -8px rgba(0, 0, 0, 0.1); adds a box shadow effect to the .movie element when the user hovers over it.

* transform: scale(1.05, 1.05); scales up the size of the .movie element by 5% on both the X and Y axis, creating a zoom-in effect when the user hovers over it.
### movie hover pseudo class
```css
140    .movie:hover {
141      box-shadow: 0px 30px 18px -8px rgba(0, 0, 0, 0.1);
142      transform: scale(1.05, 1.05);
143    }
144    
```
***

* This code is targeting the second div element inside the HTML element with the class "movie".

* width: 100%; sets the width of the second div to 100% of its container.

* height: 100%; sets the height of the second div to 100% of its container.
### div:nth-of-type(2)
```css
145    .movie div:nth-of-type(2) {
146      width: 100%;
147      height: 100%;
148    }
149    
```
***

* This code selects the second div element inside the HTML element with class movie, and then applies a style to any img element that is a child of it.

* Specifically, it sets the height and width of the img to 100%, which means it will take up the entire height and width of its parent div element.

* This ensures that the movie poster image will fill the entire div and be properly displayed.
### div:nth-of-type(2) img 
```css
150    .movie div:nth-of-type(2) img {
151      height: 100%;
152      width: 100%;
153    }
```
***

* This code is targeting the third div element inside the .movie.

* z-index: 2;: Sets the stacking order of this element. Elements with a higher z-index value appear in front of elements with a lower value.

* background-color: #343739;: Sets the background color of the element.

* padding: 16px 24px 24px 24px;: Sets the padding of the element with 16 pixels at the top, 24 pixels on the right, 24 pixels at the bottom, and 24 pixels on the left.

* position: absolute;: Sets the position of the element as absolute, which allows it to be positioned relative to its closest positioned ancestor or to the containing block.

* bottom: 0; right: 0; left: 0;: Positions the element at the bottom of its containing block and stretches it to fill the entire width of the containing block.
### div:nth-of-type(3)
```css
155    .movie div:nth-of-type(3) {
156      z-index: 2;
157      background-color: #343739;
158      padding: 16px 24px 24px 24px;
159    
160      position: absolute;
161      bottom: 0;
162      right: 0;
163      left: 0;
164    }
```
***

* This CSS code targets the span element inside the third div child element of the .movie element. It sets the font family to "Raleway" with a fallback to sans-serif if the font is not available. The text is transformed to uppercase with a font size of 13 pixels. The letter-spacing property specifies the space between each character. The font weight is set to 500 which is semi-bold and the color of the text is set to #f0f0f0 which is a light gray color.
### div:nth-of-type(3) span
```css
166    .movie div:nth-of-type(3) span {
167      font-family: "Raleway", sans-serif;
168      text-transform: uppercase;
169      font-size: 13px;
170      letter-spacing: 2px;
171      font-weight: 500;
172      color: #f0f0f0;
173    }
```
***

* movie div:nth-of-type(3) h3 uses CSS selectors to target the third h3 element inside a div element with the class name movie. The :nth-of-type(3) pseudo-class is used to select the third occurrence of the div element with the class name movie.

* margin-top, font-family, and color are applied to the targeted h3 element. The margin-top property sets the top margin of the h3 element to 5 pixels, the font-family property specifies the font family to be used for the h3 element as "Roboto Slab",
and the color property sets the color of the text inside the h3 element to #f9d3b4, which is a light shade of orange.
### div:nth-of-type(3) h3
```css
174    
175    .movie div:nth-of-type(3) h3 {
176      margin-top: 5px;
177      font-family: "Roboto Slab", serif;
178      color: #f9d3b4;
179    }
180    
```
***

* movie:hover uses the :hover pseudo-class to select the div element with the class name movie when it is being hovered over by the user.

* div:nth-of-type(2) further narrows down the selection by targeting the second occurrence of a div element inside the movie element.

* The CSS properties height and opacity are then applied to the targeted div element. The height property sets the height of the div element to 100%, which will cause it to expand to the full height of its parent element. The opacity property sets the opacity of the div element to 0.3, which will make it slightly transparent.
### div:nth-of-type(2)
```css
181    .movie:hover div:nth-of-type(2) {
182      height: 100%;
183      opacity: 0.3;
184    }
185    
```
***

* movie:hover uses the :hover pseudo-class to select the div element with the class name movie when it is being hovered over by the user.

* The code div:nth-of-type(3) further narrows down the selection by targeting the third occurrence of a div element inside the movie element.

* The CSS property background-color is then applied to the targeted div element, setting its background color to transparent.
### div:nth-of-type(3)
```css
186    .movie:hover div:nth-of-type(3) {
187      background-color: transparent;
188    }
189    
```
***

* movie:hover uses the :hover pseudo-class to select the div element with the class name movie when it is being hovered over by the user.

* The code div:nth-of-type(1) further narrows down the selection by targeting the first occurrence of a div element inside the movie element.

* The CSS property opacity is then applied to the targeted div element, setting its opacity to 1. This will make the element fully opaque.

### div:nth-of-type(1)
```css
190    .movie:hover div:nth-of-type(1) {
191      opacity: 1;
192    }
193    
```
***

* @media is a rule in CSS that enables to apply styles only when certain conditions are met. The condition is that the screen width must be less than or equal to 600 pixels.
### media query for (max-width: 600px)
```css
194    @media screen and (max-width: 600px) {
```
***

* Upon meeting the max-width limit of 600px this will implement the targetted class of .app. It will set its spacing from the top and bottom to 4rem. It will set the spacing from its right and left to 2rem.
### .app class
```css
195      .app {
196        padding: 4rem 2rem;
197      }
```
***

* When the screen width is of 600px then the padding of the search class will be of 1rem from the top and bottom. And 1.75rem from the right and left.

* It will the set its width to span the entire width of the screen. This is the reason why the user only sees the input field at the top of the screen to its maximum width.
### .search class
```css
199      .search {
200        padding: 1rem 1.75rem;
201        width: 100%;
202      }
```
***

* This targets the input field nested inside the div element with a class name of search. It sets its font size to 1rem.
### input element
```css
204      .search input {
205        font-size: 1rem;
206      }
```

***

* This targets the img element nested inside of the search div. It is the icon on the side of the input field. The width and height of the icon is set to 20px once the screen width is of 600px.
### img element
```css
208      .search img {
209        width: 20px;
210        height: 20px;
211      }
```
***

* It sets the padding of the .app element to 4rem (4 times the value of the font-size of the element) at the top and bottom, and 1rem (1 times the value of the font-size of the element) on the left and right when the screen width is less than or equal to 400 pixels.
### media query for (max-width: 400px)    
```css
213    
214    @media screen and (max-width: 400px) {
215      .app {
216        padding: 4rem 1rem;
217      }
218    
```   
***

* Here, screen refers to the device's screen, and max-width: 400px is a condition that specifies the maximum width of the screen that the styles within the media query should apply to. Here the the font size of the H1 tag will be set to 2rem once the condition of 400px of width of the screen is met.
### h1 tag
```css
219      h1 {
220        font-size: 2rem;
221      }
```
***

* The margin space from the top of the div with the class name of container.
### .container class
```css
223      .container {
224        margin-top: 2rem;
225      }
```
***

* Upon meeting the condition of maximum screen width of 400px the div element with the class name of movie will span to 100% of its width. As a result the users will only see 1 movie card displayed on the screen.
### movie class
```css
227      .movie {
228        width: "100%";
229        margin: 1rem;
230      }
```
***








