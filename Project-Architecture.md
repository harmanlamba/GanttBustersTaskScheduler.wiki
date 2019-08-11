## UML

The Software Architecture for this application was based on Object Oriented Principles, as we are using Java. The main goal was to decrease coupling and increase cohesion. Moreover, other goals of the Software Architecture were to have encapsulation, information hiding, and a good level of abstraction. 

In order to accomplish this, we ensured that we would sole assign one main job per class in order to decouple the tasks that were done. Additionally, by using interfaces and abstract classes we ensured that the main contract of the architecture could not be broken and easily swapped out in the future. This was also done thinking about possible future implementations that could be quicker. 

The basic classes are as follows:
* IO Class: Deals with the reading and the writing of the files
* Graph Class: Keeps the representation of the input graph and is used later to create the representation of the output graph during the visualization phase
* Algorithm Abstract Class: This class is essential as it describes the contract that all algorithm classes must have. The algorithms that currently inherit from this abstract class are Sequential, IDAStarBase, and IDAStarParallel.

Thought was also put into deciding design patterns to utilise. For example, the builder design pattern was used to instantiate the algorithm. This allows different algorithm types to be easily instantiated based on the input conditions.

## Build Tools

## Additional Libraries