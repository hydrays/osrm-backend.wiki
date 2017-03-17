**How to use the internal graph data structure?**

**UnpackPath**

It is in the base Class BasicRoutingInterface.
It calls UnpackCHPath with a complex callback function.
In the callback function, the second (last) parameter stores a extracted non-shortcut EdgeData. **What's the first parameter do?** I modified this callback function trying to output edgeid.
Two things are outputted: (1) edge_data.id. (2) `const auto name_index = facade.GetNameIndexFromEdgeID(edge_data.id);` What we want is output 1 to be the node or edge id of the internal edge-based-graph; and (2) to be the road name in the OSM map file.


**EdgeData** 

In datafacade_base.hpp: `using EdgeData = contractor::QueryEdge::EdgeData;`

In query_edge.hpp: 

    struct EdgeData
    {
        EdgeData() : id(0), shortcut(false), weight(0), forward(false), backward(false) {}

        template <class OtherT> EdgeData(const OtherT &other)
	{
            weight = other.weight;
            shortcut = other.shortcut;
            id = other.id;
            forward = other.forward;
            backward = other.backward;
        }
        // this ID is either the middle node of the shortcut, or the ID of the edge based node (node                  
        // based edge) storing the appropriate data. If `shortcut` is set to true, we get the middle                  
        // node. Otherwise we see the edge based node to access node data.                                            
        NodeID id : 31;
        bool shortcut : 1;
        int weight : 30;
	bool forward : 1;
     	bool backward : 1;
    } data;

**Path Data**


**Map Matching**

The actual function is in `include/engine/routing_algorithms/map_matching.hpp` and `/src/engine/plugins/match.cpp`. In the later, the function `shortest_path` is called, and I think this is the place we should modify to let the Match Service to output edge id we need. I guess the information we need is already contained in `std::vector<InternalRouteResult> sub_routes(sub_matchings.size());`, and we just need to output the edge id (and road id?). This can be done by modifying the `match.cpp` file.


** Phantom Node **

下面函数中的参数data属于struct EdgeBasedNode，其forward_segment_id和reverse_segment_id传递给了phantom node.

`PhantomNodeWithDistance MakePhantomNode(const util::Coordinate input_coordinate,
                                            const EdgeData &data) const`

所以一个phantom node应该理解成一段路（EdgeBasedNode），只不过这段路的长度需要重新计算。如果要搞清楚forward_segment_id和reverse_segment_id的含义，需要看函数EdgeBasedGraphFactory::InsertEdgeBasedNode(const NodeID node_u, const NodeID node_v)
，这个函数的输入是两个nodeBasedGraph上的node id，该函数查找以这两个node为端点的两段路（一条foward,u->v, 一条reverse, v->u），这两条路的标号传到了结构forward_segment_id和reverse_segment_id中。具体两个id做什么用还不清楚。

