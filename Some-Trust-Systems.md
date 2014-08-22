TODO figure out which metrics/criteria/properties these have.(might want to give each a code for brevity) Also put equations in and prove it.

### 'Heat' inspired
Basically vouching for someone adds a one-way heat conduction. It looks like the relaxation method can solve it.

### Weighted Averages
Basicaly each node has edges and treats them as weights, when reporting a value, it just takes the averages of given values and its own estimate.

Of course, it can give any weight to itself, i.e. it can ignore its own friends. (not really defeating, it is just very non-self-depreciative)

This approach allows for directly making estimates, as opposed to just having numerical reputations that need interpretation afterward. Note that if there are partisan players they'll go over/below their actual estimate. One big disadvantage is that there is no decrease in estimation 'ability' over a long chain of links, if no-one else votes. For this a variant that keeps track of the actual fraction of weight might be in order.

### TrustDavis
[pdf](http://www.cs.ucdavis.edu/%7Edefigued/index_files/trustdavis.pdf), [youtube](http://youtu.be/UXjIl0LZNOY), [slides](https://www.youtube.com/redirect?q=http%3A%2F%2Fwww.slideshare.net%2Faatkin1971%2Ftrustdavis-on-ethereum&redir_token=Vwo3u8zj9xHWvgs3xzYEqBIYE_d8MTQwNjU4MzQ3N0AxNDA2NDk3MDc3).