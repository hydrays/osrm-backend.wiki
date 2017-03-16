There are many data structures in this project, we need to know the attributes of these structures. But some structures' attributes is difficult to understand.

## PhantomNode
In the file `include/engine/phantom_node.hpp`,there is a struct called **PhantomNode**. It's attributes is as follows.
    
    SegmentID forward_segment_id;
    SegmentID reverse_segment_id;
    unsigned name_id;
    EdgeWeight forward_weight;
    EdgeWeight reverse_weight;
    EdgeWeight forward_weight_offset; // TODO: try to remove -> requires path unpacking changes
    EdgeWeight reverse_weight_offset; // TODO: try to remove -> requires path unpacking changes
    EdgeWeight forward_duration;
    EdgeWeight reverse_duration;
    EdgeWeight forward_duration_offset; // TODO: try to remove -> requires path unpacking changes
    EdgeWeight reverse_duration_offset; // TODO: try to remove -> requires path unpacking changes
    unsigned packed_geometry_id;
    struct ComponentType
    {
        std::uint32_t id : 31;
        std::uint32_t is_tiny : 1;
    } component;
    static_assert(sizeof(ComponentType) == 4, "ComponentType needs to be 4 bytes big");

    util::Coordinate location;
    util::Coordinate input_location;
    unsigned short fwd_segment_position;
    // note 4 bits would suffice for each,
    // but the saved byte would be padding anyway
    extractor::TravelMode forward_travel_mode;
    extractor::TravelMode backward_travel_mode;

It's hard to understand so many ids in this struct. I guess the attributes' meaning of **PhantomNode** is as follows.

| Attribute | Meaning |
|-----------|---------|
|forward_segment_id|the forward node-based graph way id ?|
|reverse_segment_id|the reverse node-based graph way id ?|
|name_id|the name of the road segment?|
|forward_weight|? don't know the meaning of weight|
|reverse_weight|?|
|forward_weight_offset|?|
|reverse_weight_offset|?|
|forward_duration|the running time of the segment? not know the speed.|
|reverse_duration|?|
|forward_duration_offset|?|
|reverse_duration_offset|?|
|packed_geometry_id||
|component||
|location||
|input_location||
|fwd_segment_position||
|forward_travel_mode|| 
|backward_travel_mode||


## SubMatching
In the file `include/engine/map_matching/sub_matching.hpp`, There are four attributes in struct **SubMatching**.

    struct SubMatching
    {
        std::vector<PhantomNode> nodes;
        std::vector<unsigned> indices;
        std::vector<unsigned> alternatives_count;
        double confidence;
    };


## Route & RouteLeg & LegGeometry
RouteLeg and LegGeometry struct are used in the function **MakeRoute** of file `include/engine/api/route_api.hpp`. The struct definition is as follows.
    
    // include/engine/guidance/route_leg.hpp
    struct RouteLeg
    {
        double distance;
	double duration;
	double weight;
	std::string summary;
	std::vector<RouteStep> steps;
    };
    // include/engine/guidance/route.hpp
    struct Route
    {
        double distance;
        double duration;
        double weight;
    };


## InternalRouteResult
The definition of **InternalRouteResult struct** is as follows.

    struct InternalRouteResult
    {
        std::vector<std::vector<PathData>> unpacked_path_segments;
        std::vector<PathData> unpacked_alternative;
        std::vector<PhantomNodes> segment_end_coordinates;
        std::vector<bool> source_traversed_in_reverse;
        std::vector<bool> target_traversed_in_reverse;
        std::vector<bool> alt_source_traversed_in_reverse;
        std::vector<bool> alt_target_traversed_in_reverse;
        int shortest_path_length;
        int alternative_path_length;

        bool is_valid() const { return INVALID_EDGE_WEIGHT != shortest_path_length; }
        bool has_alternative() const { return INVALID_EDGE_WEIGHT != alternative_path_length; }
        
        bool is_via_leg(const std::size_t leg) const
        {
            return (leg != unpacked_path_segments.size() - 1);
        }

        InternalRouteResult()
            : shortest_path_length(INVALID_EDGE_WEIGHT), alternative_path_length(INVALID_EDGE_WEIGHT)
        {
        }
    };



## PathData
The definition of **PathData struct** is as follows.

    struct PathData
    {
        // id of via node of the turn
        NodeID turn_via_node;
        // id of unpack edge  added
        EdgeID edge_id;
        // name of the street that leads to the turn
        unsigned name_id;
        // weight that is traveled on the segment until the turn is reached
        EdgeWeight weight_until_turn;
        // duration that is traveled on the segment until the turn is reached
        EdgeWeight duration_until_turn;
        // instruction to execute at the turn
        extractor::guidance::TurnInstruction turn_instruction;
        // turn lane data
        util::guidance::LaneTupleIdPair lane_data;
        // travel mode of the street that leads to the turn
        extractor::TravelMode travel_mode : 4;
        // entry class of the turn, indicating possibility of turns
        EntryClassID entry_classid;

        // Source of the speed value on this road segment
        DatasourceID datasource_id;

        // bearing (as seen from the intersection) pre-turn
        util::guidance::TurnBearing pre_turn_bearing;
        // bearing (as seen from the intersection) post-turn
        util::guidance::TurnBearing post_turn_bearing;
    };
