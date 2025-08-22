# CodeVita-problem-On-A-Cube
The sample problem "On A Cube" By tcs CodeVita solved using python. 
Here's the problem and step by step solution.

## Problem Description
A solid cube of 10 cm x 10cm x 10 cm rests on the ground.  It has a beetle on it, and some sweet honey spots at various locations on the surface of the cube.  The beetle starts at a point on the surface of the cube, and goes to the honey spots in order along the surface of the cube.

1. If it goes from a point to another point on the same face (say X to Y), it goes in an arc of a circle that subtends an angle of 60 degrees at the centre of the circle

2. If it goes from one point to another on a different face, it goes by the shortest path on the surface of the cube, except that it never travels along the bottom of the cube

The beetle is a student of Cartesian geometry, and knows the coordinates (x, y, z) of all the points it needs to go to.  The origin of coordinates it uses is one corner of the cube on the ground, and the z axis points up.  Hence, the bottom surface (on which it does not crawl) is z=0, and the top surface is z=10.  The beetle keeps track of all the distances travelled, and rounds the distance travelled to two decimal places once it reaches the next spot, so that the final distance is a sum of the rounded distances from spot to spot.

## Input
The first line gives an integer N, the total number of points (including the starting point) the beetle visits

The second line is a set of 3N comma separated non-negative numbers, with up to two decimal places each.  These are to be interpreted in groups of three as the x, y, z coordinates of the points the beetle needs to visit in the given order.

## Output 
One line with a number giving the total distance travelled by the beetle accurate to two decimal places.  Even if the distance travelled is an integer, the output should have two decimal places.

## Constraints
None of the points the beetle visits is on the bottom face (z=0) or on any of the edges of the cube (the lines where two faces meet)

2<=N<=10

# SOLUTION 

### 1. initialisation 
In the first step. we need to take inputs from the user. Number of points **N** And coordinates separated by comma, 
coordinates are stored as string , we will convert them into a list using the `split(',')` method 

```
N = int(input("enter the number of points"))
coord_string  = input(" enter the coordinates x , y and z respectively: ")
coord_list = coord_string.split(',') #the coordinates are still string, we need to convert them into numbers 
coord_list = [int(e) for e in coord_list]
```
creating a two dimensional list of points for easier access to the points


```
# A TWO DIMENSIONAL LiSt OF POINTS 
points = []
j = 0
for i in range(0 , N):
	points.append([coord_list[j] , coord_list[j+1] ,coord_list[j+2]])
	j += 3
```

