The CAT model is implemented as a PLUGIN called "prediction" inside OSRM.

*/traffic_prediction* is the main file, it calls the *osrm.Prediction* service. This is the new service we added.

*/src/engine/plugins/prediction.cpp* is the calling interface function.

