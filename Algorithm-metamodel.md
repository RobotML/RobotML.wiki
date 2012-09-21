# Algorithm in RobotML

If you take back the architecture of the platform and associated tools, there is a very important feature allowing to plug what is called "external algorithms". These algorithms are to be modelled in the platform. Here follows the different ways to reprensent them.

The text written here comes from the work session that occurred between Saadia Dhouib and B.Patin after wp2 meeting of the 19th of June, 2012.

1. definition of algorithm into component and execution into associated state machine
2. definition of algorithm into library and execution into component
3. definition of algorithm into library that are methods of class

***
## definition of algorithm into component

Operation can be defined in the component itself. This operation is associated or not to an opaque behaviour with or without a body. Assumption is that no body or no associated opaque behaviour mean implementation of an external algorithm. 

Body is qualified (c++, alf, whatever) and this qualification specifies the type of processing you can apply to it.

If no body or no opaque behaviour, when deployment is to be done, you need to know more of the operation in order to be able to generate the connection to an implementation. Thus during deployment, after specifying which component is deployed on which node, you have to define for the operation which library it is part of as well as the type of lilbrary it is (ELF, Matlab, Java, ...). These information are not part any more of the operation definition.

If there is a body that is ALF (only language defined for modelling level) then some generators are able to use these information to generate architecture of call such as pipe lines in which some operation can be called. It allows to process automatically some types of processings (Description of the subset of ALF instructions used for Athena are available in Dassault Aviation).

In order to trigger these operations they have to be associated to state machines (transitions as well as states).

***
## definition of algorithm into library

A specific component called library is incuding a list of operations that are defined as explained above. These component are using only output port services in order to specify the possible provided operation. If a component is willing to use these operations, it needs to define an input service port that will be connected to the library providing these services.

In order to know how to implement this library, *during deployement*, user will specify explicitly the library to be used at the component level. Then again, there is a need to define the actual target.

***
## methods of class

These operations are implemented in fact usually as methods of class (as an example consider the MRPT library, http://www.mrpt.org/). It is necessary to provide a methodology with a description of the signature of the operation able to specify it is associated to a class. The paradigm is that a class specify a datatype. Thus, when defining operation, it is needed to connect it to data type (we are not speaking here of inputs and outputs of the operation) and then in a component, if instanciating datatype, then operation are possible to use (if provided as above either through a definition inside the component or through a service port).