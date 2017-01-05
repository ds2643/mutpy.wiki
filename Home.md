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

The front-end of the Python interpreter is akin to the front-end of any compiler.