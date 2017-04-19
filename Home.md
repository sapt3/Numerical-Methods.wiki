## Finding roots of a polynomial using regula falsi

***
The code in this project is licensed under GNU Public License 2.0
***

The program is simply an algorithm to find the roots of an nth order polynomial using C.

The method of solving the roots is called Regula Falsi method. It improvises on the concept of bisection, which takes a long time for the equation to converge to a point. This algorithm is much quicker and relies on slopes rather than the crude midpoint for a given equation.

***
****About __Regula Falsi__****

The convergence process in the bisection method is very slow. It depends only on the choice of end points of the interval [a,b]. The function f(x) does not have any role in finding the point c (which is just  the mid-point of a and b). It is used only to decide the next smaller interval [a,c] or [c,b]. A better approximation to c can be obtained by taking the straight line L joining the points (a,f(a)) and (b,f(b)) intersecting the x-axis. To obtain the value of c we can equate the two expressions of the slope m of the line L.

***
 
