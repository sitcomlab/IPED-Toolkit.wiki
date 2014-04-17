#### Table of Contents
1. Install Node.js
2. Load the Node.js-Package "Express"
3. Creating the webserver

* * * 

## 1. Install Node.js

* Source: [https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)
* Do not use the command "sudo apt-get install nodejs", use instead a Github-repository:<br/>
`sudo add-apt-repository ppa:chris-lea/node.js`<br/>
`sudo apt-get update`<br/>
`sudo apt-get install python-software-properties python g++ make nodejs`

## 2. Load the Node.js-Package "Express"
* We need to load the Node.js-Package "Express" to create a simple Webserver
* First go to the directory of your application. In this folder you will install the packages. This is usefull, because you can use different packages in different applications and sometimes with different package-versions (our folder: "<USERNAME>:∼/IPED Development"):<br/>
`npm install express`

## 3. Creating the webserver
