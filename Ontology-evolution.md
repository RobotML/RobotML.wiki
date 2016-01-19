The goal of this page is to group the different modifications that occurs between two versions of RobotML. As we began the grouping job on the 2nd of July, 2014, there are no prior modifications mentioned. These modifications are also defined in the ontology itself using the *author* annotation.

**RobotML 3.0**
* 16/09/2015
* 22/09/2015
* 07/11/2015
* 19/01/2016
  * comments written for rules of kernel ontology
  * Suppression of properties *isAFunctionOfTime* that is not understable in *Evolution*
  * Factorisation of properties at the correct level (kernel level)
  * Work done onto the #38 Issue, *State is not State*

**RobotML 2.6**
* 26/08/2014
* 30/08/2014
* 16/09/2014
  * modification of *AutonomousRobot* (addition of information in the comment - comes from a definition issued of reference 1, page 1)
  * modification of *HybridRobot* that is no more disjoint of other mobile robots
  * introduction of *NAO individual*. This is needed in order to verify capability to introduce the different *Robotic Systems* introduced by issue [#40](https://github.com/RobotML/RobotML/issues/40).
  * introduction of animal concept to answer issue [#42](https://github.com/RobotML/RobotML/issues/42).

**RobotML 2.4**
* 13/07/2014 
* 20/07/2014
* 31/07/2014
* 04/08/2014 (finalised date for 2.4 version)
  * Modification of *ControlStationSystem* classification
  * Modification of *Robot* and creation of *AutonomousRobot*
  * Move of *isAssociatedToPO* to *kernel* ontology
  * Modification of *hasAOrigin*. Domain was changed from *Frame* to *Referential*
  * Move of  *hasAOrigin* from *kernel* to *information* ontology where *Referential* concept is defined
  * Completion of *evolvesIn* property comment and move to *environment* ontology due to the fact domain has changed from *PhysicalObject* to *SolidObject*
  * Rename *FluidObject* to *FluidicObject*
  * domain of *movesXXX* properties is no more *Agent* that is linked to volition but to mobility. Thus domain is now *Human or MobileRobot* (for the time being there is no Animal concept defined).
  * creation of *evolvesOver*
  * creation of two rules in *environment* ontology
  * renaming of *movesOverWaterbody* to *navigatesWaterbody*