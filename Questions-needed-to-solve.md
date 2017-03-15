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
|reverse_duration||
|forward_duration_offset|?|
|reverse_duration_offset|?|
|packed_geometry_id|| 