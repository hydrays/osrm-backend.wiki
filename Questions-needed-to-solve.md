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

