I use the beijing2016.osrm file in osrm-contract module.

In this module, the file named `src/contract/contractor.cpp` is of vital importance. In the **Contractor::run** method, after the procedure loads the EdgeExpandedGraph, the returned variable **max_edge_id** is 128361, while size of the vector **edge_based_edge_list** is 249629. 

But the variable **max_edge_id** seems to be the node number of the contracted graph.

I don't know the meaning of the code in the function **Contractor::LoadEdgeExpandedGraph**, and don't know how to get the *graph_header.max_edge_id* in this function.

In the constructor of graph contractor class, each edge_based_edge is copied into two copies.So the undirected graph is transformed into directed graph. The size of the new graph edges is 499258.

When osrm-contract module execute the **Contractor::WriteContractedGraph** function, the number of the nodes is 128362, the number of the edges is 695972. 

I think maybe the edges contain shortcuts in the contracted graph in this time.

So the osrm-contract module outputs a file ending with a '.hsgr' suffix. And the third module **osrm-routed** loads the '.hsgr' file into the memory. The query_graph in the facade uses the graph info in '.hsgr' file to reconstruct the contracted graph. So the number of the nodes in query_graph is 128362, the number of the edges in query_graph is 695972.



