I'm now trying to modify the 'lmatch.cpp' and use the match service result to get the car moving info on the edge-based graph. But I couldn't understand the whole content in json result returned from **Match Service**.

Then I'll try to figure out the meaning of each attribute in Match result.

The Match result consists of two parts: **matching** and **tracepoints**. The function **MatchPlugin::HandleRequest** in `src/engine/plugins/match.cpp` creates two important structure, **sub_matchings** and **sub_routes**. Data in sub_matchings is written into json result["tracepoints"] structure, while data in sub_routes is written into json result["matching"] structure. The relation is as follows.

| code variable | json structure |
|---------------|----------------|
| sub_matchings |result["matching"]|
| sub_routes    |result["tracepoints"]|

