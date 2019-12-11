# Welcome to the Ex1 wiki!

In this project, we have four main classes: Monom, Polynom, ComplexFunction, and Functions_GUI. 

## **Monom**

In the class "Monom" we can do simple functions on Monoms, such as add, multiply, equals, value at x and derivative. 

## **Polynom**

A Polynom is a collection of Monoms, so the class "Polynom" supports the same functions as the class "Monom". In addition, the functions area and root.

1) Root: Compute a value x' (x0 <= x'<= x1) for which |f(x')| < ep, assuming f(x0)*f(x1)<=0, else should throws runtimeException. This function works recursivaly: we calculate x'=(x0+x1)/2. If this is the x' that meets the conditions, we stop and return x'. If not, we see if f(x') is a positive number or not. If he is, we return root(x0,x',eps). If not, we return root(x',x1,eps).

2) Area: Compute a Riemann integral from x0 to x1 in eps steps. For more information about Riemann integral: https://en.wikipedia.org/wiki/Riemann_integral

3) Equals. Two polynoms f,g, will be called equals if they are the same size, and every Monom in f is equal to a monom in g. If there is a Monom in f that doesn't exist in g, return false.   


## **ComplexFunction**
In the class "ComplexFunction" we can create complicate functions, such as: max(mul(x^2,x),plus(x+2,2)). We can do simple functions on ComplexFunctions, such as add, multiply, divide, max, min, and compose. We can also calculate f(x) (the value of the function in a given x) and check if two Complex Functions are equals.

1) InitFromString: It work recursively. We find the left and right function, and we send each of them to the constructor. We do this until we find a Polynom or a Monom, and then we return the function. Example: max(mul(x^2,x),plus(x+2,2)). the operation is max, the left function is mul(x^2,x), and the right function is plus(x+2,2).

2) Equals: Two complexFunction will be called equals if for every x, f1(x)=f2(x). If the functions are Polynoms or Monoms, then we call the method in each class. Else, we have two complexFunction. If they are both empty, return true. If their string is the same, return true. If f1=op(g1,g2) and f2=op(g2,g1), and op is plus, mul, min or max, return true. If nothing returns true, check if for every x in an interval, f1(x)=f2(x0), return true. However, if we have f1=x, and f2=min(x,100000), the function will return true, even if they are not the same. Unfortunately, we have no way of checking for sure every function.  

## **Functions_GUI**

In the class "Functions_GUI" we can make a collections of functions. This class supports the methods of Collection, and in addition, can initialize a collection from a file, can save a collection to a file, and can draw the functions in the collection.

1) Equals: Returns true if a given object is a Functions_GUI, is the same size as this Functions_GUI, and this contains all the functions in the given Functions_GUI.

2) InitFromFile: By giving string file name this function do parsing to this class. 

3) SaveToFile: We create file and put inside him all our function collection.

4) DrawFunctions: In this method, we receive five parameters: width, the width of the opened window, in pixels; height, the height of the opened window in pixels; rx, the range of the x axis; ry, the range of the y axis; and resolution, how fluid the drawing will be. First, the function sets the size of the window with the parameters we got. Then, it calculate all the variable it needs for the drawing. The resolution is the number of steps there will be in the function. The size of every step depends on the resolution and rx. 
Next, the function draws the lines, wirtes the number of each line, and draws the x axis and y axis in a bolder font. Only now, when the preparation is over, the function goes over every function in the collection, calculates the dots (x,y) and finds their place on the window. At the end, we draw a line between (x,f(x)) and (x+step,f(x+step)).

5) DrawFunctions from a Json file: We are using external library of Google that called Gson:https://sites.google.com/site/gson/gson-user-guide.
We simply take the given file and if it is json file we convert that file to string and parse the whole string to parametes such as:width,height,Range x,Range y and resolution.
Now our case is simple because we can use the above "DrawFunctions" function.
