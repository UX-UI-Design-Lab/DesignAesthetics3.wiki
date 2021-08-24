agenda:

1. variable
2. system variables: width and height
3. define your own variables - using var, let, const 
4. activity: drawing a grid system (modular design)
5. for-statement (how to start, how to end, the interval)
6. assignment2

---

### variables

As we start draw multiple components, a more efficient solution to manage the numbers would be desired. Variable in programming is a kind of container you can store a certain data (including numbers). Or you can think it as post-it where you may write a phone number for example. If you are asked to recall the number, you will simply take that post-it to refer to the phone number. If there is any changes in number, you will correct the number on the post-it, but as far as you can access the post-it, you can easily use that phone number. 

In p5, there are some variables you can easily refer to the data in the current setting. For example, the canvas size - you can call width and height to get the current canvas's width and height. 

     function setup() {
       createCanvas(400, 400);
     }

     function draw() {
       console.log(width);
     }

This will show the current canvas width = 400 in Console window.

It is useful when you want to use the current canvas size as a reference of frame. For example, I would like to draw a circle fully fit into the canvas (diameter = width) and exactly centered in the canvas (center_x = width/2).

      circle(centerX, centerY, diameter); // this is the syntax

Originally I used to use 400 like this:
     
      circle(200, 200, 400); // calculated 400/2 

but, when the canvas size has been changed (ex. 600, 600) like this:

     function setup() {
       createCanvas(600, 600);
     }

I should write the code again for the circle:

     circle(300, 300, 600); // calculated 600/2

If there are many lines of code that depends on the canvas width or height, it is not convenient to change the numbers one by one manually (and it is really easy to make mistakes). It would be great to link those numbers into a variable that can be automatically changed its value (=data or number inside of that variable). 

For that needs, there is a system variable - width and height. 

      circle(width/2, height/2, width); // this is actual code with variables

* change the canvas size into (400, 600) -- how does it change with your circle?
* try with ellipse(center_x, center_y, width, height) - can you see how the width and height variables work?

### more of system variables

One of useful system variables you may want to remember is windowWidth and windowHeight. You can use it to set the canvas like this:

     createCanvas(windowWidth, windowHeight);

it refers to the window size when the code runs and it doesn't automatically refresh (and redraw) if you change the browser window size during your code is running. (we will learn how to refresh screen later).

The other variables you may like is mouseX and mouseY -- the browser always detect where your mouse is and remember the location. For example, if you want to draw a circle centered on your mouse position:

     circle(mouseX, mouseY, width/2);

(and this will give you lots of ideas how you can make some interesting interactive work!)

