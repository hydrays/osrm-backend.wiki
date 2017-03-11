In OSRM extractor module, the file `src/extractor/extractor.cpp` is the core file of this module. The function `Extractor::run` is the most important function. The **main processing procedure of extractor module** is in `Extractor::run ` function. Many function related to write files are called in `Extractor::run` function. 

Some sample function call are as follows:  

`Extractor::run`(src/extractor/extractor.cpp)   
　　---> `timestamp_out.write`  
　　---> `ExtractionContainers::PrepareData`　(src/extractor/extraction_containers.cpp)  
　　　　---> `ExtractionContainers::WriteNodes`　(src/extractor/extraction_containers.cpp)  
　　　　---> `ExtractionContainers::WriteEdges`　(src/extractor/extraction_containers.cpp)  
　　　　---> `ExtractionContainers::WriteRestrictions`　(src/extractor/extraction_containers.cpp)  
　　　　---> `ExtractionContainers::WriteCharData`　(src/extractor/extraction_containers.cpp)   
　　---> `Extractor::WriteProfileProperties`　(src/extractor/extractor.cpp)   
　　---> `Extractor::BuildEdgeExpandedGraph`　(src/extractor/extractor.cpp)   
　　　　---> `EdgeBasedGraphFactory::Run`　(src/extractor/edge_based_graph_factory.cpp)  
　　　　　　---> `EdgeBasedGraphFactory::GenerateEdgeExpandedNodes`　(src/extractor/edge_based_graph_factory.cpp)  
　　　　　　---> `EdgeBasedGraphFactory::GenerateEdgeExpandedEdges`　(src/extractor/edge_based_graph_factory.cpp)  
　　　　---> `Extractor::WriteCompressedNodeBasedGraph`　(src/extractor/extractor.cpp)   
　　　　---> `Extractor::WriteTurnLaneData`　(src/extractor/extractor.cpp)   
　　　　---> `CompressedEdgeContainer::SerializeInternalVector`　(src/extractor/extractor.cpp)     
　　　　---> `Extractor::WriteIntersectionClassificationData`　(src/extractor/extractor.cpp)   
　　---> `Extractor::BuildRTree`　(src/extractor/extractor.cpp)   
　　　　---> `StaticRTree::StaticRTree(Constructor)`　(include/util/static_rtree.cpp)     
　　---> `Extractor::WriteNodeMapping`　(src/extractor/extractor.cpp)   
　　---> `Extractor::WriteEdgeBasedGraph`　(src/extractor/extractor.cpp) 

By the way, most file name are defined in  struct ExtractorConfig(include/extractor/extractor_config.cpp).  

[Watch the file name definitions](https://github.com/hydrays/osrm-backend/blob/test/include/extractor/extractor_config.hpp).The test branch has the newest file names.

The relationship between **Extractor Function** and **Intermediate file** are in the following table.

| File type | Extractor Function               |         file_name                                        |
|-----------|---------------------------------------|-------------------------------------------------|
|`.osrm`<br>`.timestamp`|`Extractor::run`|timestamp_file_name|
|`.osrm`|`ExtractionContainers::WriteNodes`<br>`ExtractionContainers::WriteEdges`|output_file_name|
|`.osrm`<br>`.restrictions`| `ExtractionContainers::WriteRestrictions`|restriction_file_name |
|`.osrm.names`|`ExtractionContainers::WriteCharData`| names_file_name |
|`.osrm`<br>`.properties`|`Extractor::WriteProfileProperties`|profile_properties<br>_output_path|
|`.osrm`<br>`.cnbg_to_ebg`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedNodes`|cnbg_ebg_mapping_path|
|`.osrm.edges`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|edge_output_path|
|`.osrm.tld`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|turn_lane_data<br>_file_name|
|`.osrm`<br>`.edge_segment`<br>`_lookup`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|edge_segment<br>_lookup_path|
|`.osrm`<br>`.turn_weight`<br>`_penalties`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|turn_weight<br>_penalties_path|
|`.osrm`<br>`.turn_duration`<br>`_penalties_path`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|turn_duration<br>_penalties_path|
|`.osrm`<br>`.turn_penalties`<br>`_index`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|turn_penalties_index_path|
|`.osrm.cnbg`|`Extractor::`<br>`WriteCompressedNodeBasedGraph`|compressed_node_based<br>_graph_output_path|
|`.osrm.tls`|`Extractor::WriteTurnLaneData`|turn_lane<br>_descriptions_file_name|
|`.osrm.geometry`|`CompressedEdgeContainer::`<br>`SerializeInternalVector`|geometry_output_path|
|`.osrm.icd`|`Extractor::`<br>`WriteIntersectionClassificationData`|intersection_class<br>_data_output_path|
|`.osrm.ramIndex`|`StaticRTree::StaticRTree`|rtree_nodes_output_path|
|`.osrm.fileIndex`|`StaticRTree::StaticRTree`|rtree_leafs_output_path|
|`.osrm.nodes`|`StaticRTree::StaticRTree`|rtree_nodes_output_path|
|`.osrm.nodes`|`Extractor::WriteNodeMapping`|node_output_path|
|`.osrm.ebg`|`Extractor::WriteEdgeBasedGraph`|edge_graph_output_path|