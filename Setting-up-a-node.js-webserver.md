## Installation of node.js under Ubuntu

Up to now we installed not the newest version of node.js, but an older version (0.6.x). To install, just run

`sudo apt-get install nodejs` on your Ubuntu system.

## Creating a first server

Node.js is now being installed, but to get started you have to define the webserver. To get a first working version create a new javascript-file e.g. test.js containing the following code:
```javascript
var http = require("http"); //loading the http module
http.createServer(function(req, res){	//create a new server instance
	res.writeHeader(200, {"Content-Type" : "text/html"});	//Set the content-type of the response
	res.end("<!DOCTYPE HTML><head><title>IPED-Development</title></head><body><h1>Welcome!</h1></body></html>");	//a little response message
}).listen(8080); //the server will listen on port 8080

```

## Running the test-server 

After the following steps you are able to run the test-server. You installed node.js and created a javascript-file containing the necessary information. 
To start the server just run `node *yourfilename*.js`. So in this scenario the command would be `node test.js`. 

## Requesting the server

last but not least just open your web-browser and enter the servers adress where you installed node.js, following a ":" and the portnumber you stated in the javascript-file. 
Following the example given above, imagine the servers IP where you installed node.js on would be 123.123.1.1. 
To access the server you would need to enter `123.123.1.1:8080` into your browsers adress bar. 
