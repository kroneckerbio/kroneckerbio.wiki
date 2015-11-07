There are several ways to build models in Kronecker:

* **Programmatically mass action.** KroneckerBio provides Matlab functions to build a mass action model piece-by-piece. You can even build a model from the command line, though normally, you would put the commands into a script for easy editing and rerunning. The advantage of this method is that you get the full power of a programming language, such as looping to create many similar species and defining subroutines to easily add similar reactions. The disadvantage is that is can be a little verbose, as each component must be a valid Matlab statement. Here is a example of a Matlab script that builds a simple KroneckerBio model representing the reaction `A + B <-> C`:

```
m = InitializeModelMassAction('Equilibrium');

m = AddCompartment(m, 'Solution', 3, 1);

m = AddState(m, 'A', 'Solution', 1);
m = AddState(m, 'B', 'Solution', 2);
m = AddState(m, 'C', 'Solution', 0);

m = AddOutput(m, 'A', 'A');
m = AddOutput(m, 'B', 'B');
m = AddOutput(m, 'C', 'C');

m = AddParameter(m, 'kf', 5);
m = AddParameter(m, 'kr', 3);

m = AddReaction(m, '', {'A', 'B'}, 'C', 'kf', 'kr');

m = FinalizeModel(m);
```

* **Programmatically analytic** KroneckerBio also provides Matlab functions for building an analytic model piece-by-piece. This allows more flexibility in the design of the model because all reaction rates can be arbitrary analytic expressions. Here is how one would build the Equilibrium model from above:

```
m = InitializeModelAnalytic('Equilibrium');

m = AddCompartment(m, 'Solution', 3, 1);

m = AddState(m, 'A', 'Solution', 1);
m = AddState(m, 'B', 'Solution', 2);
m = AddState(m, 'C', 'Solution', 0);

m = AddOutput(m, 'A', 'A');
m = AddOutput(m, 'B', 'B');
m = AddOutput(m, 'C', 'C');

m = AddParameter(m, 'kf', 5);
m = AddParameter(m, 'kr', 3);

m = AddReaction(m, '', {'A', 'B'}, 'C', 'kf*A*B', 'kr*C');

m = FinalizeModel(m);
```

* **KroneckerBio model file.** If you are simply writing a model, you often want to do that as concisely as possible. Using a special file format designed for KroneckerBio, you can write down a mass action model and read it in using `LoadModelMassAction`. For example, the Equilibrium model from above can be written:

```
% Compartment Equilibrium
Solution 3 1

% States Solution
A 1
B 2
C

% Outputs
A A
B B
C C

% Parameters
kf 5
kr 3

% Reactions Solution
A B C 0 kf kr
```

* **SBML mass action model.** KroneckerBio can read SBML files with the help of the libSBML toolbox (included) or Simbiology (not so included). Using the KroneckerBio function `LoadModelSbmlMassAction`, you can read SBML models or Simbiology model objects in as KroneckerBio mass action models. Of course, some SBML models are not mass action; an error will be thrown if the model cannot be represented as mass action.

* **SBML analytic model** If the model is not a mass action model, almost all of KroneckerBio can still be used. All of the methods for simulation, fitting, parameter uncertainty, topology uncertainty, and experimental design are available. The only functions not available are those for modifying models, though Simbiology provides a programmatic and graphical interface for doing so before sending it to KroneckerBio.