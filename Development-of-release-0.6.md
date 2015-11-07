This wiki page is for followup of the meeting on 11/2. Go ahead and add your changes here.

## Target Audiences
Overview of the main types of users and their workflows.
* Developer/user (us mainly) that actively extend kroneckerbio with new functionality as our work/research requires. More tolerant of using the whole API, including supposedly internal interfaces that we really shouldn't be calling directly so much.
* User who just wants to build, fit, and simulate simple models (1 model, 1 or several very similar experiments, `observationLinearWeightedSumOfSquares` fits only). This can be some of our collaborators in academia, pharma, etc.

## Specific use cases
List both the real problem and ideal ways to model it. Let's focus this section on real use cases we have actually seen, either in our own work or in other's work. Try to include tricky cases. We can't do everything, but it would be nice to see the real cases that can't covered.

### PKPD models
* Giving doses: At particular times, a certain amount of drug is given. Best modelled as list of discrete times and amounts to change a particular state of the system.
* A glucose clamp experiment: An experiment in which the experimenter monitors a patient's blood glucose level and increases and decreases the rate of glucose infusion to maintain a desired level. Best modelled as a reaction introduced by an experiment that both reads states of the model and responses to them.
* Day to day variability: For reasons unknown the rate that a drug enters a patient's blood varies from injection to injection. Best modelled as a parameter multiplied by a step function with random heights, whose variance is dependent on another parameter, and whose actual values change from patient to patient, but remain constant through repeated simulation in fitting.
* Dose titration: A patient increases his dose until either efficacy is reached (bad molecule below threshold) or side effect occurs (good molecule below threshold). Best modelled as ODE events that affect dose decisions later. Note that I use differentiable step functions to keep my systems analytic, but fitting discrete events like this is mathematically infeasible.
* Dose optimization: Given a certain amount of drug per week, optimize both the timing and amounts of each dose to achieve maximum efficacy. Best modeled as doses having parameters in their times and amounts.

### Topology determination
* Many models to many experiments: Define multiple experiments to be applied to each of multiple models. Best modelled as experiments definable separate from the models.

### Experimental design
* Observation schemes: Comparing multiple ways to observe a model under certain experimental conditions without having to resimulate the entire system. Best modelled as observation schemes definable separate from experimental conditions; or as memoization of simulations.

### Periodic systems
* Peak optimization: Detect the peaks in a nonlinear periodic model and optimize the height and width. Best modelled as events that detect the derivative crossing zero and computation of gradient on parameters that affect the width and height of peaks.

### Automatic equilibrium
* Steady state: Start the simulation from a steady state, not the initial conditions. Best modelled as having a separation between initial conditions and start of experiment. Because biological models are turing complete, there is no way to find a steady state consistent with the initial conditions without simulating the system until it stops changing and no way to tell whether or not a system will ever reach steady state.
* Periodic steady state: Start the simulation from the periodic steady state. Like a regular steady state, there is no guaranteed algorithm to find a periodic steady state. If there is a forcing function, it is pretty easy to find the period and then use that.

### General modelling
* Put species in compartments: Even when this doesn't matter for the math, it is nice to be able to organize the species of a model. Best modelled as a special model type that organizes things biologically and builds the math stuff automatically.
* Organize model: Classifying parameters, species, reaction, and compartments according to their true type, not their math type. See previous.
* Concentrations: Measuring things in concentration by default rather than amount. See previous.

## Desired Features and Priority
### Kevin
* Nonlinear mixed effects modeling (NLME) that specifies additional parameters and error terms for the model, integrates additional sensitivities from those new parameters, and calculates radically different objective functions from arbitrary sensitivities. More sophisticated algorithms require 2 levels of optimization: for each step of the "outer" optimization that calculates obj and obj grad wrt main paramters, perform an "inner" optimization that calculates optimal individual parameters.
* Ability to specify complicated fitting regimes like multiple models, multiple experiments per model, some parameters shared between everyone, others within certain groups, others individual-specific.

## Implementation Ideas
(this is kind of vague)