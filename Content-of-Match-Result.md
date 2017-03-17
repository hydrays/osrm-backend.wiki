I'm now trying to modify the 'lmatch.cpp' and use the match service result to get the car moving info on the edge-based graph. But I couldn't understand the whole content in json result returned from **Match Service**.

Then I'll try to figure out the meaning of each attribute in Match result.

The Match result consists of two parts: **matching** and **tracepoints**. The function **MatchPlugin::HandleRequest** in `src/engine/plugins/match.cpp` creates two important structure, **sub_matchings** and **sub_routes**. Data in sub_matchings is written into json result["tracepoints"] structure, while data in sub_routes is written into json result["matching"] structure. The relation is as follows.

| code variable | json structure |
|---------------|----------------|
| sub_matchings |result["tracepoints"]|
| sub_routes    |result["matching"]|

The tracepoints in sub_matchings and waypoints in sub_routes have a mapping relation, for some tracepoints couldn't be matched. The outliers in tracepoints are not in the waypoints. So the size of waypoints is no more than the size of tracepoints.

The `sub_matching` is a **SubMatchingList(same as std::vector<map_matching::Submatching>)** struct variable.
The **SubMatching** struct has an attribute `std::vector<unsigned> indices`, this indices vector record the tracepoints index mapping to matched waypoints id.   

For example, `indices[1] = 3;` means that the first waypoint in SubMatching vector is exactly the third tracepoint in parameter.coordinate vector(input tracepoints coordinate list). The json result["tracepoints"] of Match service is a list of tracepoints info. Each element in the list has two indices: **"matchings_index"** and **"waypoint_index"**. **matchings_index** means the match id that the tracepoint could be matched to(There might be more than one matchings). **waypoints_index** means the matched_id that the tracepoint belong to(same as index in SubMatching.nodes).

So the **indice** attribute in SubMatching.nodes could match waypoint to the tracepoint, the indice is the tracepoint id, while the **waypoints_index** attribute in Match Json result could match tracepoint to the waypoint, the waypoints_index is the waypoint id.

 

