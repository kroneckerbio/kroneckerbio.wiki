# Development of release 0.6
This wiki page is for followup of the meeting on 11/2. Go ahead and add your changes here.

## Target Audience and Use Cases
Overview of the main types of users and their workflows.
* Developer/user (us mainly) that actively extend kroneckerbio with new functionality as our work/research requires. More tolerant of using the whole API, including supposedly internal interfaces that we really shouldn't be calling directly so much.
* User who just wants to build, fit, and simulate simple models (1 model, 1 or several very similar experiments, `observationLinearWeightedSumOfSquares` fits only). This can be some of our collaborators in academia, pharma, etc.

## Desired Features and Priority
### Kevin
* Nonlinear mixed effects modeling (NLME) that specifies additional parameters and error terms for the model, integrates additional sensitivities from those new parameters, and calculates radically different objective functions from arbitrary sensitivities. More sophisticated algorithms require 2 levels of optimization: for each step of the "outer" optimization that calculates obj and obj grad wrt main paramters, perform an "inner" optimization that calculates optimal individual parameters.
* Ability to specify complicated fitting regimes like multiple models, multiple experiments per model, some parameters shared between everyone, others within certain groups, others individual-specific.

## Implementation Ideas
(this is kind of vague)