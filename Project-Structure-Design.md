The CAT model is implemented as a PLUGIN called "prediction" inside OSRM.

*/traffic_prediction* is the main file, it calls the *osrm.Prediction* service. This is the new service we added.

*/src/engine/plugins/prediction.cpp* and */include/engine/plugins/prediction.hpp* is the calling interface function.

*/include/engine/traffic_prediction/traffic_prediction.hpp* is currently the actual problem. It is a modified version of */include/engine/routing_algorithms/routing_base.hpp* (I cannot remember clearly). This is the file we can start work with. What I modified is the *operate()* function. 这个函数的作用是把输入的两个GPS坐标点之间的最短路径找出来，然后试图输出路径的详细信息，包括每一段路的id，这是现在我们最关心的。