There are many algorithms used in OSRM project.

## Map-Matching Algorithm
In OSRM project, map-matching algorithm is used to map the GPS coordinates onto the OSRM road network. The concrete algorithm is **Hidden Markov Map Matching algorithm**. The following paper introduces this algorithm in the project.

[Hidden Markov Map Matching Through Noise and Sparseness](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/map-matching-ACM-GIS-camera-ready.pdf)
***

## R-Tree Spatial-Search Algorithm
In this project, the topology structure of road network is saved in the r-tree structure. Here is the paper which introduced the principle of r-tree structure. 

[R-Trees - A Dynamic Index Structure for Spatial Searching](http://www.cs.uml.edu/~cchen/580-S06/reading/Gut84.pdf)

http://www.cs.uml.edu/~cchen/580-S06/reading/KF94.pdf

http://repository.cmu.edu/cgi/viewcontent.cgi?article=1586&context=compsci

//[1] "On Packing R-Trees"; I. Kamel, C. Faloutsos; 1993; DOI: 10.1145/170088.170403
//[2] "Nearest Neighbor Queries", N. Roussopulos et al; 1995; DOI: 10.1145/223784.223794
//[3] "Distance Browsing in Spatial Databases"; G. Hjaltason, H. Samet; 1999; ACM Trans. DB Sys

***

Then, I'll make some notes about this paper.

An index based on objects’ spatial loca­tions is desirable, but classical one­ dimensional database indexing structures are not appropriate to multi-dimensional spatial searching.