'''Here is the program for FUNCONCEPT.1 series to make function able to draw circle as per user command'''
#defining the speed of tracy 
speed(10)

#declaration of circle
def draw_circle(radius):
    penup()
    right(90)
    forward(radius)
    left(90)
    pendown()
    circle(radius)
    penup()
    setposition(0,0)

#Asking for three input to draw circle of each
first_input = int(input("How should be the first circle radius : "))
second_input = int(input("How should be the second circle radius : "))
third_input = int(input("How should be the third circle radius : "))

#main code to work for us
draw_circle(first_input)
draw_circle(second_input)
draw_circle(third_input)
