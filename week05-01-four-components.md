agenda:

1. more drawings (polygons, bezier curves) 
2. activity: assemblage of four+ components
3. Q&A, troubleshooting

---

### polygon

we will explore how to draw polygon by using `beginShape()` and `endShape()`

You will put vertices and they will be connected as a shape. 

https://p5js.org/reference/#/p5/beginShape

* can you draw a pentagon?

### map 

let's assign one of the vertex with mouse position. 
You will find that the mouse-following vertex can change the shape in the unexpected way. -- To limit the change as you want, you can use map().

If I want to make the vertex only from 100 - 200 by mapping mouseY's movement from 0 - height:

      let mapY = map(mouseY, 0, height, 100, 200);

### regular polygon (equilateral + equiangular)

we can use FOR and rotation to make a regular polygon. a bit of trigonometry helps.

      let polygon = 5;
      let radius = mouseX - width / 2;
      let angle = 2 * PI / polygon;      // or TAU for 2*PI or TWO_PI
  
      translate(width/2, height/2);
  
      beginShape();
      for (var i = 0; i <= polygon; i++) {
         var x = cos(angle * i) * radius;
         var y = sin(angle * i) * radius;
         vertex(x, y);
       }
      endShape();


