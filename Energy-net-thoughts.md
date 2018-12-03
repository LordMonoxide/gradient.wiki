Energy net:
- List of all nodes and their locations
- Method for calculating the fastest route between nodes
- Map of shortest route to each node? n*n routes, may get huge...
- When a block is added, check all nets and see if it's adjacent to any
  - May have to create a new single-block net
  - May have to merge two existing nets
- Sinks should request energy from the net each tick if they need it
  - All sources should output a fraction of the requested energy
    - Note: not all sources may have a path to the sink, even if they're in the same net

Maybe nets should only exist where wires can path to each other? Eg. two nets split by a transformer are technically connected, but a sink on one side can't pull power from a source on the other...
