This page will introduce GraphContractor and QueryGraph structure, and interpret the relation between GraphContractor and QueryGraph.

## GraphContractor
The **GraphContractor structure** is used to contract the initial edge-based graph. After loading the edge-based graph(`src/contractor/contractor.cpp Contractor::LoadEdgeExpandedGraph`), `Contractor::Run` function calls the constructor of **GraphContractor**.

The contract process in the constructor of **GraphContractor** is a process which iterate through the **edge_based_edge_list**. The concrete step in the for-loop is as follows:

- **remove eigen-loops** (self-loop edge)
- **remove parallel edges**, when there are several edges between the same source and target node, then we choose the forward_edge and reverse_edge with the minimum edge_data weight, edge_data duration.
- when the forward_edge weight equals reverse_edge weight, **merge the directed edges into bidirectional edge**. 
- Otherwise, **insert separate edges** into origin edge_based_edge list.


## QueryGraph
to do

## Relation between GraphContractor and QueryGraph
to do