## Design Phase
* Made rough sketches of our UI design (Eric, Harman)
* We decided on three main views: The input graph being searched, the Gantt Chart of the current schedule and a table of the schedule information. 
* The plan was to make all views live updating and accessible via tabbed panes.
* Basic stats agreed upon: Time elapsed, thread count (for parallelisation), processor count (for task scheduling), Nodes changing colour to represent them being searched by the algorithm. 

## Implementation Phase
* Implemented our core design features: Time elapsed
* How we deal with parallelisation: Added a dropdown list of the thread you want to visualise. The 3 views are representative of 1 thread, which is by default thread 1.
* It became clear during the optimisation of the algorithm that we'd like to display the branch pruning stats and memory usage stats in the visualisation, too.

## Testing Phase
The team played around with the implementation and reported many bugs and stylistic issues. A couple of examples are listed below.
* The infamous GraphStreme node "jiggling" issue. Nodes start vibrating like jelly if you move them around too much
* Rethought colouring choices after seeing how hard it was to distinguish between processor colours. Fixed this issue by ensuring the generated colours would highly contrast each other.
