MutPy: Mutation Testing in Python
======

Consider the following scenario: You inherit a sizable Python module at your new job that seems well documented and tested. You have insufficient external validation of the project's quality because it has not been released outside your company. At the same time, the opportunity cost of examining all the tests is too high: You don't want to waste valuable time familiarizing yourself with implementation details.

Tests generally serve as evidence supporting the theory that a program meets its specification. In this example, you lack sufficient evidence to believe that the tests achieve this end.

In this line of thought, you need a tool to test the quality of your tests. What criteria should be used for soundness of tests? Perhaps **the sensitivity of the tests to bugs in the program under test**.

The broad idea:
------
MutPy randomly adds bugs to the program's source to see if doing so causes the tests to fail more frequently than they would otherwise.

Approach:
------
Let's think about what happens when you run a Python program.

Python is an interpreted, dynamically-typed language.

The front-end of the Python interpreter is akin to the front-end of any compiler. Looking deeper, we can express the function of this front end using psudo-Haskellian type signatures:
```
lexer :: source str -> stream of tokens
parser :: stream of tokens -> abstract syntax tree
semantic validation :: abstract syntax tree -> bool
evaluation :: abstract syntax tree -> code objects
```
Keep in mind we're painting with broad brush strokes.

Mutation testing acts on an abstract syntax tree:
```
mutation :: abstract syntax tree -> abstract syntax tree
transformation :: node of type a -> node of type a
```
For instance, randomly landing on a function that turns a string to a bool transforms that function to another function that transforms the string to a different bool.

Key limitation:
------
Unfortunately, we have limited information about the semantics of the program at the type level because Python is dynamically typed, so, by definition, this information is only known at run-time.

Within these limits, we are therefore constrained to a limited subset of the language. We compromise by only mutating constants. This introduces bias to the approach. If we traverse a program and apply mutations to random constants, but the program has few constants, the approach doesn't tell us much. Additionally, there is no guarantee that the dependence on constants is equally spread among units under test.

Result
------
We randomly change randomly selected constants on loop and observe the result:
e.g.,
```
def a2tgq():
    ''' the answer to life's great question '''
    return 42
```
may become:
```
def a2tgq():
    ''' the answer to life's great question '''
    return 2
```