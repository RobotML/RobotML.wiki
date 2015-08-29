In order for a profile to exist that allows modelling of DEVS compliant systems, there is a number of steps to follow as described below:

1. [[Update the ontology - DEVS needs|OntologyUpdateDevs]]: As it is many issues remain considering the ontology. The goal of this step is to prepare the work below thus the different accomodation to be done will be linked to the needs of the DEVS ontology. 
2. [[Creation of DEVS ontology|DevsExtension]]: As it is the ontology is not speaking of DEVS at all. A new layer based upon the System ontology is necessary in order to take this into account.
3. Update of RobotML profile: during the first two steps, some update of the ontology could provoke the modification of the associated metamodel
4. Creation of DEVS profile: it is necessary to define which concepts will be included in the DSL and which concepts will be described using the DSL.
5. [[Elaboration of model-to-model transformation|ModelToModel]]: creating the Model-to-model transformation

The following picture illustrates the work to be done in order to integrate the DEVS theory into the ontology and the metamodel / DSL. It also specifies what is to be done considering its use in the global development process. In order to find the complete description of the work considering what is coming after the ontology and the metamodel / DSL, you have to go to the [Athéna-VLE project wiki](https://github.com/RobotML/Athena-VLE/wiki). The steps presented above are covering only the part of the work dedicated to models and DSL.

![process development schematic](https://github.com/RobotML/RobotML/wiki/resources/sourceImages-4.png)

The following picture is ordering the different tasks with respect to their dependencies. It is to be noted that the ontology review will go on during the complete process.

![process development ordering](https://github.com/RobotML/RobotML/wiki/resources/sourceImages-6.png)