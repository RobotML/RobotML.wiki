## Specification of Model-to-Model transformation

There is a two steps approach to consider:


1. **DEVS profile**: In order to apply a Model-to-Model transformation, there is a need to create a meta-model thus a profile. This means before that the ontology must be completed (see https://github.com/RobotML/RobotML/wiki). Then a specific profile will be extracted using whole or part of the properties defined in the ontology.
2. **Transformation from a RobotML model to a DEVS model**: The modelling work is done using the RobotML DSL. Then there is a need to update this model into one other DEVS model. There are two starting points in the models for this transformation:

  1. [[Deployement plan as the starting point for generation|Deployement plan as the starting point]]: The goal of this transformation is to generate a complete application able to model the behaviour of a complex system.
  2. [[System definition as the starting point|System as the starting point]]: The goal of this transformation is to generate dynamic objects able to implement part of behaviours of complex systems.

The candidate technology is the QVTo tool (see https://wiki.eclipse.org/M2M/Operational_QVT_Language_%28QVTO%29).