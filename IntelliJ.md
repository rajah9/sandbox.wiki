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

## Infix notation and Live Templates
IntelliJ lets you complete code statements in several different ways.
* Infix notation.
** To create a loop that goes over each variable, try typing the variable name, a .fori. It should expand into a for loop that creates an index.
** To create a loop that creates a foreach, type the variable name and then a .for. It will expand into a foreach loop.
* Live templates. Look at Settings -> Live templates.
** With these, you can ifn or ifnn and a tab to get if null or if not null constructs.
** You can also construct your own.
*** I added a logging category and set logdecl to private final org.slf4j.Logger log = org.slf4j.LoggerFactory.getLogger(this.getClass());, as I had done before, in Eclipse. 
*** You can also add variables. I set logstart to be log.info("Entering $METHOD$.");. Then I pressed the Edit Variable button and told it that the expression to use was a predefined methodName(). 

