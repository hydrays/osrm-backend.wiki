In OSRM project, it uses a design pattern called facade to encapsulate the data such as edge_based graph infomation, r-tree indexing-search structure,etc.

So it's important to understand the content of datafacade.

The **mapping between file-read and memory block** is interpreted in other pages.

## GetNameForID
the datafacade uses **GetNameForID** function to read road name data from **Road_Name data block** in the memory. The road name data in this block comes from the intermediate file called `.osrm.`