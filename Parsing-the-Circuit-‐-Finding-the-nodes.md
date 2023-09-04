## Preprocessing

An essential pre-processing step involves consolidating all ground components into a single main ground. This ensures that the node identification algorithm functions reliably, regardless of the number of ground symbols present in the circuit. This straightforward task involves two steps: (i) selecting a random ground component in the circuit (will serve as the main ground), and (ii) traversing through the list of connections and updating any connection that starts or ends at a ground symbol to instead start or end at the chosen main ground.

## Identifying the nodes - Algorithm

The identification of nodes stands as the pivotal pre-simulation step, as all subsequent simulation algorithms heavily rely on it. This process employs a modified Breadth-First Search (BFS) algorithm, commencing from the main ground of the circuit, which is guaranteed to be one, after the modification discussed above. Due to the unique structure of an analog circuit, certain adaptations are necessary for BFS. Notably, all components’ ends must be interconnected, eliminating any isolated endpoints, and the components connected to the first port do not comprise the entire node.

The search process is implemented using two mutually recursive functions: `searchCurrentNode` and `searchCurrentCanvasState`, initially called by: 

```fsharp
searchCurrentCanvasState [] [ground.IOPorts[0]] [[]]
```

The following PDF aims to demostrate step-by-step how the algorithm works using an example circuit. 

[identifyingTheNodes.pdf](https://github.com/tomcl/ADDIE/files/12515103/identifyingTheNodes.pdf)
