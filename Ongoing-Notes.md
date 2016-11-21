# IDM-kMDC TSP Implementation
This implementation has some very weird edge cases. In particular, there is no provision made for when a node's collection point should actually be placed inside it's communication radius. Instead, the algorithm as published always puts the collection point on the edge of radius. To illustrate this, consider three segments forming an obtuse triangle with height r/2 and base length r * n where r is the communication radius of a segment and n > 2. In addition, assume that the two segments at the base of the triangle are part of the convex hull around all segments.

             B
             |
    A--------+----------C
             |
             B'

The current implementation would place the collection point for B, B', below the line AC. While this will work, by simply travelling in a straight line on AC, an MDC would still be able to communicate with B and not have to travel over the longer AB'C path.

This optimization has been implemented in wsnsims and appears to work well, though I have not collected raw data comparing the two methods at this time.

# ToCS Path Optimization
When balancing the tour lengths by adjusting rendezvous points and segment cluster membership, ToCS can get into some troublesome corner cases. These all revolve around attempting to define "optimal" as "balanced." For instance, if a simulation run contains a single small cluster among other, much larger, clusters, ToCS will try to increase the size of the small cluster's tour by bringing the cluster's rendezvous point closer to the centroid. However, it often occurs in such cases that even if the rendezvous point is moved directly on top of the centroid, the cluster's path length is still "much shorter" than the average and the clusters as a whole will remain unbalanced.

As the invariant for the optimization loop is "while there are clusters who's paths are not balanced," this presents a problem. Once the rendezvous point is on the centroid, moving it further away from the cluster just introduces needless work for the MDC - effectively negating the effect of the optimization rounds. Therefore, we need to define "optimal" a little more carefully than just "balanced."

The ToCS implementation of wsnsims will check for this situation and not include these types of clusters during optimization. This seems to be in line with the spirit of the ToCS optimization round, if not explicitly described in the paper. 