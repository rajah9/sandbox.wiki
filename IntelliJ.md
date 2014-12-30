I'm using the Ultimate Edition IntelliJ IDEA 14.0.2. 

## UML creation and forward engineering
From the [JetBrains website](https://www.jetbrains.com/idea/webhelp10.5/uml.html).

## Creating a diagram
* Right-clicked on a src folder and chose New -> Diagram -> Java Class Diagram. Called it Hello.uml.
* Right-clicked on the background of the diagram and said New -> Class. Used a class name of EulerProblem2. Used a package name of com.sandbox, to match the existing flow.
* Right-clicked on it and created a new field, fibs, of type ArrayList<Integer>.
* Right-clicked on it and created a new constant field, _LARGESTFIB, and initialized to 4,000,000.
* Right-clicked on it and created a new method, public void buildFibs, with a single parameter of largest.
* Right-clicked on it and created a new method, public int sumEvenFibs, with no parameters.

Created a new class, Fibonacci.
Right-clicked on EulerProblem2, and created a new Line-To, and pointed it to Fibonacci.

Refactored and pulled buildFibs and fibs up.

## Generating the class
Select a class and press F4. This will generate the classes and jump to source.

## Make sure to save the diagram
If you forget, it's easy to regenerate with right-click and Add class to diagram. 