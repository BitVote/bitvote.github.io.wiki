TODO figure out which metrics/criteria/properties these have.(might want to give each a code for brevity) Also put equations in and prove it.

### 'Heat' inspired
Basically vouching for someone adds a one-way heat conduction. It looks like the relaxation method can solve it.

### Weighted Averages
Basicaly each node has edges and treats them as weights, when reporting a value, it just takes the averages of given values and its own estimate.

Of course, it can give any weight to itself, i.e. it can ignore its own friends. (not really defeating, it is just very non-self-depreciative)

This approach allows for directly making estimates, as opposed to just having numerical reputations that need interpretation afterward. Note that if there are partisan players they'll go over/below their actual estimate. One big disadvantage is that there is no decrease in estimation 'ability' over a long chain of links. For this a variant that keeps track of the actual fraction of weight might be in order.