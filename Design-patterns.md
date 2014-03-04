### Dynamic proxy class in Java
- From [oracle](http://docs.oracle.com/javase/6/docs/technotes/guides/reflection/proxy.html)
- Lecture [slides](http://userpages.umbc.edu/~tarr/dp/lectures/DynProxies-2pp.pdf)
  - towards the end it provides one example of using dynamic proxy as a decorator to add logging capability

### Visitor, double-dispatch
- http://userpages.umbc.edu/~tarr/dp/lectures/Visitor-2pp.pdf

### State, strategy
- http://userpages.umbc.edu/~tarr/dp/lectures/StateStrategy-2pp.pdf
  - good examples of state pattern (SPOP)
  - Null object pattern with strategy (for times when there's nothing to do, or when no strategy is needed instead of doing null check use null object with no-op)