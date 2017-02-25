1. Compile and install the OSRM package.
2. Process the beijing2016.osm file. This file can be downloaded from my server.
3. cd traffic_prediction; mkdir build; cd build; cmake ..; make; traffic_prediction ../../build/beijing2016.osrm
(../../build/beijing2016.osrm is the processed osrm file)

