# About.

This is the 'index' page which is used to give a top-level explanation of the project.


## Using this documentation: How do?
On the right is a navigation bar which will be populated with links that lead to pages representing modules in this project. They (links) will have a naming convention reflecting where they sit in the project relative to the project-root directory. Their order will be chronological, or at least in the order which makes sense when considering the first point listed below.

<br>
Each file (except this one) will be structured as follows:

- 1 Narrative which explains the problem the current module tries to solve.
- 2 Index of functions/methods.
- 3 Examples.
- 4 Same as 2 but expanded (list on point 2 will be linked to this section).


## Conceptual project structure for /preprocessing/ (Python stuff).

Currently, the overall approach has been to create a set of fairly small packages which are combined/glued with a command line interface located in main.py. This is a good approach (arguably) because it gives a simple mental model through a clean project structure: *just use the CLI, that's the starting point of everything.*

This is opposed to having several modules which reference each other and loose snippets of code -- that quickly leads to spaghetti code. However, there are a couple of trade-offs;

- main.py can get a bit big (a few hundred lines of code).
- Development has some formalitise: creating a new module and testing it with 'real' data requires the usage of a hook in main.py.


I think the trade-off is reasonable, especially considering that this project isn't too big (*main.py* won't be too inflated).


## Conceptual project structure for /front/ (JS stuff).
ToDo