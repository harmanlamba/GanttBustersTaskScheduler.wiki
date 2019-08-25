## Design Phase
* Made rough sketches of our UI design (Eric, Harman)
* We decided on three main views: The input graph being searched, the Gantt Chart of the current schedule and a table of the schedule information. 
* The plan was to make all views live updating and accessible via tabbed panes.
* Basic stats agreed upon: Time elapsed, thread count (for parallelisation), processor count (for task scheduling), Nodes changing colour to represent them being searched by the algorithm. 
* UML took into account the "wiring" interfaces needed between the Algorithm classes and the GUI
* Focus on separate views so the user won't be distracted / overwhelmed by too much information on the screen

## Implementation Phase
* Technologies used: JavaFX, Graphstreme, Jfoenix - all as decided in design phase.
* Implemented our core design features: Time elapsed / timer, stats panel, input graph view, gantt chart view and table schedule view.
* How we deal with parallelisation: Added a dropdown list of the thread you want to visualise. The 3 views are representative of 1 thread, which is by default thread 1. Again,l the goal was to keep it simple - 4 different views of graphs / gantt charts and tables would be too much man!
* It became clear during the optimisation of the algorithm that we'd like to display the branch pruning stats and memory usage stats in the visualisation, too.
* Spent time stylizing the GUI to give a unique finish.

## Testing Phase
The team played around with the implementation and reported many bugs and stylistic issues. A couple of examples are listed below.
* The infamous GraphStreme node "jiggling" issue. Nodes start vibrating like jelly if you move them around too much
* Rethought colouring choices after seeing how hard it was to distinguish between processor colours. Fixed this issue by ensuring the generated colours would highly contrast each other.
