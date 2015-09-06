#### Table of Contents
1. [Install Node.js](#1-install-nodejs)
2. [Load the Node.js-Package "Express"](#2-load-the-nodejs-package-express)
3. [Creating a webserver](#3-creating-a-webserver-example)
4. [Configurate the webserver](#4-configurate-the-webserver)

* * * 

## 1. Install Node.js
* Source: [https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)
* Do not use the command "sudo apt-get install nodejs", use instead a Github-repository of Chris/Lea:<br/>
`sudo add-apt-repository ppa:chris-lea/node.js`<br/>
`sudo apt-get update`<br/>
`sudo apt-get install python-software-properties python g++ make nodejs`

## 2. Load the Node.js-Package "Express"
* We need to load the Node.js-Package "Express" to create a simple Webserver
* First go to the directory of your application. In this folder you will install the packages. This is usefully, because you can use different packages in different applications and sometimes with different package-versions (our folder: "<USERNAME>:∼/IPED Development"):<br/>
`sudo npm install express`

## 3. Creating a webserver (Example)
* Create a new JS-File named "server.js" on your local computer:<br/>
```javascript
var express = require('express');
var app = express();

app.set("view options", {layout: false});
app.use(express.static(__dirname + '/public'));

app.get('/api-url/:id', function(req, res){
	res.send('Hello World' + req.params.id);
	console.log(req.params.id);
});

app.listen(8080);
console.log("App listens on http://localhost:8080");
```
* Create a new folder named "public" and insert into it a new simple "index.html" for testing (see all files in the GitHub-Respository)
* Upload the files via FTP into the folder: "<USERNAME>:∼/IPED Development"<br/>
* Change to your terminal/console and go to the folder: "<USERNAME>:∼/IPED Development"
* Start the Node.js-Server with<br/>
`sudo node server.js`
* To stop the Node.js-Server press keys "CTRL + C" or exit the console
* **Attention: the latest version is stored at GitHub! The code could be changed!**

## 4. Configurate the webserver
* Source: [http://github.com/nodejitsu/forever](http://github.com/nodejitsu/forever)
* Because the webserver can only start by your command in the terminal/console it depends on your connection. So when you exit the console or exit the Node.js-Console to make a other command it shutdown the server. So it is usefully to install a package called "Forever", which runs the server automatically without a Node.js-Console.
* `sudo npm install forever -g`
* So you don't need to start the Node.js-Server with the command "node server.js", you can use the command<br/>
`sudo forever start server.js`
* If you want to stop the server, use the command<br/>
`sudo forever stop server.js`
* For restarting, use the command<br/>
`sudo forever restart server.js`
