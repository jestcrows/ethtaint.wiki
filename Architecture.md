The ethtaint project targets this architecture.

![](https://raw.githubusercontent.com/wiki/jestcrows/ethtaint/image/ethtaintComponent.png)

* An [object model](https://github.com/jestcrows/ethtaint/wiki/Data-Specification) specifies the core data.
* A cache stores chain data locally. Initially memory cache. Modular so file system storage could be added in the future.
* A chain agent acquires Ethereum information. Initially using Etherchain. Modular so it can be interfaced with a local node in the future.
* The taint tracker executes the main aim of tracking specified taint.
* An API server provides JSON responses to RPCs.
* A web interface provides a visual representation of identified taint. Updates as new information is received.