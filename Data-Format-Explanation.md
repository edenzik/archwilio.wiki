==**Data format needed from backend:**==  
There are two format files added in the folder;  
 1. data_format.json  
* contain course information needed from backend. Each array stands for a status for that semester, means the students choose which courses in that semester. In the visualized network, each node represents a status. 
 2. visualization_format.js  
* Nodes represents a status, and edges represents relations between different nodes. 
* Please refer to document: [http://visjs.org/docs/network/#importing_data](http://visjs.org/docs/network/#importing_data)
* There are couples of way to visualize data. It would be great if I could get an object stated in the javascript file. Also you can send me an json object exported from GEPHI. 
* Still need to figure out how to visualize each paths. It seems that vis js doesn't provide "path" feature.
  