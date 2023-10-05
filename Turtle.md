Turtle graphics is an implementation of the popular geometric drawing tools
In Python, turtle graphics provides a representation of a physical “turtle” (a little robot with a pen) that draws on a sheet of paper on the floor.


## Import

* **from turtle import *  ** - this imports a large amount of object (might lead to a name conflict). But you can use objects without specifying the namespace such as: forward()
* **import turtle** - you`ll now need to specify the namespace: turtle.forward()
* **import turtle as t** - same specification, but shorter: t.forward()


## Basics

```
color('green') # color of the pen
fillcolor('violet') # color for filling
width(10) # width of the pen

begin_fill() # the starting point of filling

# triangle
right(45)
forward(104)
right(135)
forward(73)
right(90)
forward(77)

end_fill() # the ending point of filling (without it filling doesnt work)

# backward triangle
backward(77) #doesnt change the direction of the pen
backward(77)
right(45)
forward(104)

up() 

right(135)
forward(77)

down()

right(90)
forward(154)

up()

if not abs(pos()) < 1: # if the coordinates are less than 1, then they are around zero, which means, that we are home. If this condition is not true, then:  . abs takes the number without considering its sign
    home() # get back to its starting position (0, 0) (still draws if you dont UP th pen)


print(pos()) # returns the coordinates of the turtle (position) 

clearscreen() # clear the window

mainloop() # so that the window doesnt automatically close

```



## Object oriented

We can import the **Turtle** class and create instances of it. That way we can have as many turtles as we want


```
from turtle import Turtle # importing Turtle class


t = Turtle() # creating an instance of the class
t2 = Turtle() # second instance


# now we'll have two turtles


# Note the line. t.screen is an instance of the Screen 
# that a Turtle instance exists on; 
# it’s created automatically along with the turtle.

t.color("violet")
t2.color("green")

t.screen.title('Turtles are cool')
t.screen.bgcolor('blue')

angle = 50
steps = 20
for i in range(100):
    t.right(angle)
    t.fd(steps) # forward
    angle +=20
    steps += 5
    t2.right(angle)
    t2.fd(steps)
    


t.screen.mainloop()
```


***

# Functions


## Settings

### Mode

There`re three modes for turtle:


* **'standard'**  - to the right (east) - counterclockwise

* **'logo'** - upward (north) - clockwise

* **'world'** - uses user-defined “world coordinates”. Attention: in this mode angles appear distorted if x/y unit-ratio doesn’t equal 1.


```
mode("logo")   # resets turtle heading to north
print(mode()) # 'logo'
```


### Degrees

```
turtle.degrees(fullcircle=360.0)
```

Parameters
fullcircle – a number

Set angle measurement units, i.e. set number of “degrees” for a full circle. Default value is 360 degrees.


'''
360 degrees in a full circle
1 unit = 1/360
90 degrees =  90/360 -> 1/4 - quarter


400 degrees in a full circle
90 degrees = 1/4*400 -> 100

'''
turtle.degrees(360) # changing measurments to original
print(turtle.heading()) # 90
```

### Radians

```
turtle.radians()
```

Set the angle measurement units to radians. Equivalent to **degrees(2*math.pi)**.

```
turtle.home()
turtle.left(90)
turtle.heading()
90.0
turtle.radians()
turtle.heading()
1.5707963267948966
```



*** 

## Position

```
turtle.goto(60,30)
turtle.setpos(20,80) 
turtle.setposition(0, 0) 
turtle.setx(20) #setting only one coordinate
turtle.sety(-20)
turtle.home()
```

### Heading

```
turtle.setheading(to_angle)
turtle.seth(to_angle)
turtle.heading() -> returns the headed angle
```

Return the turtle’s current heading.
Set the orientation of the turtle to to_angle. 

Here are some common directions in degrees:

![2023-09-29_06-28-53](https://github.com/Thralldomm/ege_python/assets/107311216/ea0ed409-b9d7-405c-b17d-66fd9b482b5d)

```
turtle.home()
turtle.left(67)
turtle.heading() #67.0
```


### Towards

Return the angle between the line from turtle position to position specified by (x,y), the vector or the other turtle. This depends on the turtle’s start orientation which depends on the mode - “standard”/”world” or “logo”.

```
turtle.towards(x, y=None)
```

Parameters:
x – a number or a pair/vector of numbers or a turtle instance
y – a number if x is a number, else None

![1](https://github.com/Thralldomm/ege_python/assets/107311216/cf213928-cc28-4ea7-8ad5-79726c6e8007)

```
turtle.fd(10)
print(turtle.towards(0,0))
turtle.rt(90)
turtle.fd(10)
print(turtle.towards(0,0))
```


### Distance

```
turtle.distance(x, y=None) # (turtle)
```

Parameters:
x – a number or a pair/vector of numbers or a turtle instance
y – a number if x is a number, else None

Return the distance from the turtle to (x,y), the given vector, or the given other turtle, in turtle step units.

```
turtle.home()
turtle.distance(30,40) # 50
turtle.distance((30,40)) # 50
joe = Turtle()
joe.forward(77) 
turtle.distance(joe) # 77
```


### Poly

**turtle.begin_poly()**
Start recording the vertices of a polygon. Current turtle position is first vertex of polygon.

**turtle.end_poly()**
Stop recording the vertices of a polygon. Current turtle position is last vertex of polygon. This will be connected with the first vertex.

**turtle.get_poly()**
Return the last recorded polygon.

```
turtle.home()
turtle.begin_poly()
turtle.fd(100)
turtle.left(20)
turtle.fd(30)
turtle.left(60)
turtle.fd(50)
turtle.end_poly()
p = turtle.get_poly()
print( p)
```



***

## Figures

### Circle

```
turtle.circle(radius, extent=None, steps=None)
```

Parameters:

* radius – a number
* extent – a number (or None)
* steps – an integer (or None)


```
turtle.circle(50)  
turtle.circle(120, 180)  # draw a semicircle
turtle.circle(160, 270, 20) # the circle doesnt break, it continues to draw, the radius is bigger
```


### Dot

```
turtle.dot(size=None, *color)
```

Parameters:
* **size** – an integer >= 1 (if given)

* **color** – a colorstring or a numeric color tuple


```
for x in range(0, 100, 10):
  for y in range(0, 100, 10):
    turtle.up()
    turtle.goto(x , y )
    turtle.down()
    turtle.dot()
```

![2023-09-29_07-19-18](https://github.com/Thralldomm/ege_python/assets/107311216/128e3a68-1167-4cd8-9b97-2f81f8d86c3d)


### Stamp

Draws a turtle shape on the current position. Used to mark the location.

```
astamp = turtle.stamp() # stores the ID of stamp
turtle.fd(50)
turtle.clearstamp(astamp) # deletes the stamp via its ID

turtle.clearstamps(2) # delete first 2 stamps
turtle.clearstamps(-2) # delete last 2 stamps
turtle.clearstamps() # delete all stamps
```


## Animation


### Write

```
turtle.write(arg, move=False, align='left', font=('Arial', 8, 'normal'))
```

Parameters
* arg – object to be written to the TurtleScreen
* move – True/False
* align – one of the strings “left”, “center” or right”
* font – a triple (fontname, fontsize, fonttype)

Write text - the string representation of arg - at the current turtle position according to align (“left”, “center” or “right”) and with the given font. If move is true, the pen is moved to the bottom-right corner of the text. By default, move is False.


```
turtle.write("We are at = ", True, align="center")
turtle.write(str(turtle.pos()), True)
```

### Appearance

* turtle.hideturtle()
* turtle.showturtle()
* turtle.isvisible()

### Shape

```
turtle.shape(name=None)
```

Parameters
name – a string which is a valid shapename

Set turtle shape to shape with given name or, if name is not given, return name of current shape. Shape with name must exist in the TurtleScreen’s shape dictionary. Initially there are the following polygon shapes: “arrow”, “turtle”, “circle”, “square”, “triangle”, “classic”. 

```
turtle.shape()
'classic'
turtle.shape("turtle")
turtle.shape()
'turtle'
```


### Size

```
turtle.resizemode(rmode=None)
```

Parameters
rmode – one of the strings “auto”, “user”, “noresize”

Set resizemode to one of the values: “auto”, “user”, “noresize”. If rmode is not given, return current resizemode. Different resizemodes have the following effects:

* “auto”: adapts the appearance of the turtle corresponding to the value of pensize.
* “user”: adapts the appearance of the turtle according to the values of stretchfactor and outlinewidth (outline), which are set by [shapesize()]
* “noresize”: no adaption of the turtle’s appearance takes place.

resizemode("user") is called by _shapesize()_

```
turtle.resizemode() # 'noresize'
turtle.resizemode("auto")
turtle.resizemode() # 'auto'
```

***

```
turtle.shapesize(stretch_wid=None, stretch_len=None, outline=None)
turtle.turtlesize(stretch_wid=None, stretch_len=None, outline=None)
```

Parameters
* stretch_wid – positive number
* stretch_len – positive number
* outline – positive number

Return or set the pen’s attributes x/y-stretchfactors and/or outline. Set resizemode to “user”. If and only if resizemode is set to “user”, the turtle will be displayed stretched according to its stretchfactors: 
_stretch_wid_ is stretchfactor perpendicular to its orientation, 
_stretch_len_ is stretchfactor in direction of its orientation, 
_outline_ determines the width of the shape’s outline.

```
turtle.shapesize() # (1.0, 1.0, 1)
turtle.resizemode("user")
turtle.shapesize(5, 5, 12)
turtle.shapesize() # (5, 5, 12)
turtle.shapesize(outline=8)
turtle.shapesize() # (5, 5, 8)
```

### Clone

Create and return a clone of the turtle with same position, heading and turtle properties.

```
mick = Turtle()
joe = mick.clone()
```

### Undo

```
turtle.undo()
```

Undo (repeatedly) the last turtle action(s). Number of available undo actions is determined by the size of the undo-buffer.

```
for i in range(4):
    turtle.fd(50); turtle.left(80)
 
for i in range(8):
    turtle.undo()
```


**turtle.setundobuffer(size)**

Parameters
size – an integer or None

Set or disable undobuffer. If size is an integer, an empty undobuffer of given size is installed. size gives the maximum number of turtle actions that can be undone by the undo. If size is None, the undobuffer is disabled.

```
turtle.setundobuffer(42)
```


**turtle.undobufferentries()**
Return number of entries in the undobuffer.

```
while undobufferentries():
    undo()
```


### Reset

Delete the turtle’s drawings from the screen, re-center the turtle and set variables to the default values.

***
turtle.goto(0,-22)
turtle.left(100)
turtle.position() # (0.00,-22.00)
turtle.heading() # 100.0

turtle.reset()

turtle.position() # (0.00,0.00)
turtle.heading() # 0.0
***


### Clear

```
turtle.clear()
```

Delete the turtle’s drawings from the screen. Do not move turtle. State and position of the turtle as well as drawings of other turtles are not affected.


### Speed

```
speed(speed=None)
```

Set the turtle’s speed to an integer value in the range 0..10. If no argument is given, return current speed.

If input is a number greater than 10 or smaller than 0.5, speed is set to 0. Speedstrings are mapped to speedvalues as follows:

* **“fastest”**: 0
* **“fast”**: 10
* **“normal”**: 6
* **“slow”**: 3
* **“slowest”**: 1

Speeds from 1 to 10 enforce increasingly faster animation of line drawing and turtle turning.

Attention: speed = 0 means that no animation takes place. forward/back makes turtle jump and likewise left/right make the turtle turn instantly.


```
turtle.speed('slow')
turtle.speed(8)
turtle.speed(12) # 0
```


## Events


Parameters
* fun – a function with two arguments which will be called with the coordinates of the clicked point on the canvas
btn – number of the mouse-button, defaults to 1 (left mouse button)
* add – True or False – if True, a new binding will be added, otherwise it will replace a former binding


```
turtle.onclick(fun, btn=1, add=None)
```

Bind fun to mouse-click events on this turtle. If fun is None, existing bindings are removed. Example for the anonymous turtle, i.e. the procedural way:

```
def turn(x, y):
    left(180)

onclick(turn)  # Now clicking into the turtle will turn it.
onclick(None)  # event-binding will be removed
```

***
```
turtle.onrelease(fun, btn=1, add=None)
```

Bind fun to mouse-button-release events on this turtle. If fun is None, existing bindings are removed.

```
class MyTurtle(Turtle):
    def glow(self,x,y):
        self.fillcolor("red")
    def unglow(self,x,y):
        self.fillcolor("")

turtle = MyTurtle()
turtle.onclick(turtle.glow)     # clicking on turtle turns fillcolor red,
turtle.onrelease(turtle.unglow) # releasing turns it to transparent.
```

***

```
turtle.ondrag(fun, btn=1, add=None)
```

Bind fun to mouse-move events on this turtle. If fun is None, existing bindings are removed.

Remark: Every sequence of mouse-move-events on a turtle is preceded by a mouse-click event on that turtle.

```
turtle.ondrag(turtle.goto)
```

Subsequently, clicking and dragging the Turtle will move it across the screen thereby producing handdrawings (if pen is down).