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

## Functions

### Mode

There`re three modes for turtle:


* **'standard'**  - to the right (east) - counterclockwise

* **'logo'** - upward (north) - clockwise

* **'world'** - uses user-defined “world coordinates”. Attention: in this mode angles appear distorted if x/y unit-ratio doesn’t equal 1.


```
mode("logo")   # resets turtle heading to north
print(mode()) # 'logo'
```


### Position

```
turtle.goto(60,30)
turtle.setpos(20,80) 
turtle.setposition(0, 0) 
turtle.setx(20) #setting only one coordinate
turtle.sety(-20)
turtle.home()
```

#### Heading

```
turtle.setheading(to_angle)
turtle.seth(to_angle)
turtle.heading() -> returns the headed angle
```

Set the orientation of the turtle to to_angle. Here are some common directions in degrees:

![2023-09-29_06-28-53](https://github.com/Thralldomm/ege_python/assets/107311216/ea0ed409-b9d7-405c-b17d-66fd9b482b5d)


### Figures

#### Circle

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


#### Dot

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


#### Stamp

Draws a turtle shape on the current position. Used to mark the location.

```
astamp = turtle.stamp() # stores the ID of stamp
turtle.fd(50)
turtle.clearstamp(astamp) # deletes the stamp via its ID

turtle.clearstamps(2) # delete first 2 stamps
turtle.clearstamps(-2) # delete last 2 stamps
turtle.clearstamps() # delete all stamps
```


### Animation

#### Undo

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



#### Speed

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