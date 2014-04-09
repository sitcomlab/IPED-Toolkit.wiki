## Installation of node.js under Ubuntu

Up to now we installed not the newest version of node.js, but an older version (0.6.x). To install, just run

`sudo apt-get install nodejs` on your Ubuntu system.

## Creating a first server

Node.js is now being installed, but to get started you have to define the webserver. To get a first working version create a new javascript-file e.g. test.js containing the following code:
```javascript
var http = require("http"); //loading the http module
http.createServer(function(req, res){	//create a new server instance
res.writeHeader(200, {"Content-Type" : "text/plain"});	//Set the content-type of the response
res.end("Es geht!");	//a little response message
}).listen(8080); //the server will listen on port 8080
```

## Running the test-server 

After the following steps you are able to run the test-server. You installed node.js and created a javascript-file containing the necessary information. 
To start the server just run `node *yourfilename*.js`. So in this scenario the command would be `node test.js`. 

