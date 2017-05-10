I use the beijing2016.osrm file in osrm-contract module.

In this module, the file named `src/contract/contractor.cpp` is of vital importance. In the **Contractor::run** method, after the procedure loads the EdgeExpandedGraph, the returned variable **max_edge_id** is 128361, while size of the vector **edge_based_edge_list** is 249629.

