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