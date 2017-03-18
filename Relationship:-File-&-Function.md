In OSRM extractor module, the file `src/extractor/extractor.cpp` is the core file of this module. The function `Extractor::run` is the most important function. The **main processing procedure of extractor module** is in `Extractor::run ` function. Many function related to write files are called in `Extractor::run` function. 

在OSRM的extractor模块中，文件`src/extractor/extractor.cpp`是这个模块的核心文件。函数`Extractor::run`是最重要的一个函数。**Extractor模块的主要处理过程**在`Extractor::run`函数中。许多和写文件相关的函数在`Extractor::run`中被调用。

All the write-file function call in Extractor module are as follows:  

Extractor模块中和写文件相关的全部函数调用如下所示：

`Extractor::run`(src/extractor/extractor.cpp)   
　A--> `timestamp_out.write`  
　A--> `ExtractionContainers::PrepareData`　(src/extractor/extraction_containers.cpp)  
　　B--> `ExtractionContainers::WriteNodes`　(src/extractor/extraction_containers.cpp)  
　　B--> `ExtractionContainers::WriteEdges`　(src/extractor/extraction_containers.cpp)  
　　B--> `ExtractionContainers::WriteRestrictions`　(src/extractor/extraction_containers.cpp)  
　　B--> `ExtractionContainers::WriteCharData`　(src/extractor/extraction_containers.cpp)   
　A--> `Extractor::WriteProfileProperties`　(src/extractor/extractor.cpp)   
　A--> `Extractor::BuildEdgeExpandedGraph`　(src/extractor/extractor.cpp)   
　　B--> `EdgeBasedGraphFactory::Run`　(src/extractor/edge_based_graph_factory.cpp)  
　　　C--> `EdgeBasedGraphFactory::GenerateEdgeExpandedNodes`　(same as above)  
　　　C--> `EdgeBasedGraphFactory::GenerateEdgeExpandedEdges`　(same as above)  
　　B--> `Extractor::WriteCompressedNodeBasedGraph`　(src/extractor/extractor.cpp)   
　　B--> `Extractor::WriteTurnLaneData`　(src/extractor/extractor.cpp)   
　　B--> `CompressedEdgeContainer::SerializeInternalVector`　(src/extractor/extractor.cpp)     
　　B--> `Extractor::WriteIntersectionClassificationData`　(src/extractor/extractor.cpp)   
　A--> `util::serializeVector`　(src/extractor/extractor.cpp)   
　A--> `Extractor::BuildRTree`　(src/extractor/extractor.cpp)   
　　B--> `StaticRTree::StaticRTree(Constructor)`　(include/util/static_rtree.cpp)     
　A--> `Extractor::WriteNodeMapping`　(src/extractor/extractor.cpp)   
　A--> `Extractor::WriteEdgeBasedGraph`　(src/extractor/extractor.cpp) 

Note that there are three hierarchies in the above graph. The **A hierarchy function** is called in `Extractor::run` directly, the **B hierarchy function** is called by A hierarchy function, the **C hierarchy function** is called by B hierarchy function.

注意上图中有三个层次，**位于A层次的函数**直接被`Extractor::run`调用，**位于B层次的函数**被A层函数调用，**位于C层次的函数**被B层函数调用。

By the way, all the output file names of Extractor module are defined in  struct ExtractorConfig(include/extractor/extractor_config.cpp).  

此外，Extractor模块中全部的输出文件名定义在ExtractorConfig结构体中。

[Watch the file name definitions](https://github.com/hydrays/osrm-backend/blob/test/include/extractor/extractor_config.hpp).The test branch has the newest file names(the OSRM version of master branch is out of date).

[查看文件名的定义](https://github.com/hydrays/osrm-backend/blob/test/include/extractor/extractor_config.hpp)。test分支有最新的文件名(master分支的OSRM版本较旧)。

The relationship between **Extractor Function** and **Intermediate file** are in the following table. Each column represents file type, extrator function name and file path variable name(in project source code, in `extractor_config.hpp`)。 

**Extrator函数**和**中间文件**的关系如下表所示。表的每一列类型依次为文件类型，Extractor函数名，文件路径变量名(源代码中的变量名,在`extractor_config.hpp`中)。

| File type | Extractor Function Name               |         File Path Name                                        |
|-----------|---------------------------------------|-------------------------------------------------|
|`.osrm`<br>`.timestamp`|`Extractor::run`|timestamp_file_name|
|`.osrm`|`ExtractionContainers::WriteNodes`<br>`ExtractionContainers::WriteEdges`|output_file_name|
|`.osrm`<br>`.restrictions`| `ExtractionContainers::`<br>`WriteRestrictions`|restriction_file_name |
|`.osrm.names`|`ExtractionContainers::WriteCharData`| names_file_name |
|`.osrm`<br>`.properties`|`Extractor::WriteProfileProperties`|profile_properties<br>_output_path|
|`.osrm`<br>`.cnbg_to_ebg`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedNodes`|cnbg_ebg<br>_mapping_path|
|`.osrm.edges`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|edge_output_path|
|`.osrm.tld`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|turn_lane_data<br>_file_name|
|`.osrm`<br>`.edge_segment`<br>`_lookup`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|edge_segment<br>_lookup_path|
|`.osrm`<br>`.turn_weight`<br>`_penalties`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|turn_weight<br>_penalties_path|
|`.osrm`<br>`.turn_duration`<br>`_penalties`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|turn_duration<br>_penalties_path|
|`.osrm`<br>`.turn_penalties`<br>`_index`|`EdgeBasedGraphFactory::`<br>`GenerateEdgeExpandedEdges`|turn_penalties<br>_index_path|
|`.osrm.cnbg`|`Extractor::`<br>`WriteCompressedNodeBasedGraph`|compressed_node<br>_based_graph<br>_output_path|
|`.osrm.tls`|`Extractor::WriteTurnLaneData`|turn_lane<br>_descriptions_file_name|
|`.osrm.geometry`|`CompressedEdgeContainer::`<br>`SerializeInternalVector`|geometry_output_path|
|`.osrm.icd`|`Extractor::`<br>`WriteIntersectionClassificationData`|intersection_class<br>_data_output_path|
|`.osrm.enw`|`util::serializeVector`|edge_based_node<br>_weights_output_path|
|`.osrm.ramIndex`|`StaticRTree::StaticRTree`|rtree_nodes_output_path|
|`.osrm.fileIndex`|`StaticRTree::StaticRTree`|rtree_leafs_output_path|
|`.osrm.nodes`|`Extractor::WriteNodeMapping`|node_output_path|
|`.osrm.ebg`|`Extractor::WriteEdgeBasedGraph`|edge_graph_output_path|