## Machanism of OSRM file read and write 
In OSRM extractor module, the file `src/extractor/extractor.cpp` is the core file of this module. The function `Extractor::run` is the most important function. The **main processing procedure of extractor module** is in `Extractor::run ` function. Many function related to write files are called in `Extractor::run` function. 

Some sample function call are as follows:  

`Extractor::run`(src/extractor/extractor.cpp)   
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
　　　　---> `Extractor::WriteIntersectionClassificationData`　(src/extractor/extractor.cpp)   
　　---> `Extractor::BuildRTree`　(src/extractor/extractor.cpp)   
　　　　---> `StaticRTree::StaticRTree(Constructor)`　(include/util/static_rtree.cpp)     
　　---> `Extractor::WriteNodeMapping`　(src/extractor/extractor.cpp)   
　　---> `Extractor::WriteEdgeBasedGraph`　(src/extractor/extractor.cpp) 

By the way, most file name are defined in  struct ExtractorConfig(include/extractor/extractor_config.cpp).  
[Watch the file name definitions](https://github.com/hydrays/osrm-backend/blob/master/include/extractor/extractor_config.hpp).

The relationship between **Extractor Function** and **Intermediate file** are in the following table.

| File type | Extractor Function            |         Description                                        |
|-----------|-------------------------------|------------------------------------------------------------|
|`.osrm`    |`ExtractionContainers::WriteNodes`|                                                            |
|`.osrm`    |                               |                                                            |
|`.osrm`    |                               |                                                            |
|`.osrm`    |                               |                                                            |
|`.osrm`    |                               |                                                            |
|`.osrm`    |                               |                                                            |
|`.osrm`    |                               |                                                            |
## OSRM write file



## OSRM read file