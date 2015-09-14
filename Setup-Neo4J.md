#### Table of Contents
1. [Preparation (Java)](#1-preparation-java)
2. [Installing Neo4J](#2-installing-neo4j)
3. [Configurate the Neo4J-Server](#3-configurate-the-neo4j-server)

* * * 

## 1. Preparation (Java)
* Login in to your server
* We make use of Oracle Java (Source: [http://www.delimited.io/blog/2014/1/15/getting-started-with-neo4j-on-ubuntu-server](http://www.delimited.io/blog/2014/1/15/getting-started-with-neo4j-on-ubuntu-server) )
* First, you have to update the server:<br/> `sudo apt-get update`
* Because there is a problem with the "add-apt-repository: command not found" we have to install a little package:<br/> `sudo apt-get install python-software-properties`
* The next step is to add the Java Repository<br/> `sudo add-apt-repository ppa:webupd8team/java`
* Update the package-list:<br/> `sudo apt-get update`
* Then install Java:<br/> `sudo apt-get install oracle-java7-installer`
* Finally check if everything is okay<br/> `java -version`
* and <br/> `javac -version`

## 2. Installing Neo4J

* Source: [http://docs.neo4j.org/chunked/stable/server-installation.html](http://docs.neo4j.org/chunked/stable/server-installation.html)
* At first you have to download the latest version of Neo4J on your local computer. Go to [http://www.neo4j.org/download](http://www.neo4j.org/download)
* Upload the .tar(.gz)-file via FTP to the server
* Unzip the **.tar-file** with the command:<br/> `tar -cf <filename>`
* Or unzip the **.tar.gz-file** with the command:<br/> `tar -xzf <filename>`
* After that, change to the directory<br/> `NEO4J_HOME`
* Install Neo4J with the command<br/> `sudo ./bin/neo4j-installer install`
* Check the status with the command<br/> `sudo service neo4j-service status`
* If the databse isn't already running, start it with<br/> `sudo service neo4j-service start`
* If you want to stop the service use the command<br/> `sudo service neo4j-service stop`
<br/>
<br/>

#### Alternative
* Source: [http://www.neo4j.org/download/linux](http://www.neo4j.org/download/linux)<br/>
``` Bash
# start root shell
sudo -s
# Import our signing key
wget -O - http://debian.neo4j.org/neotechnology.gpg.key | apt-key add - 
# Create an Apt sources.list file
echo 'deb http://debian.neo4j.org/repo stable/' > /etc/apt/sources.list.d/neo4j.list
# Find out about the files in our repository
apt-get update
# Install Neo4j, community edition
apt-get install neo4j
# start neo4j server, available at http://localhost:7474 of the target machine
neo4j start
```
## 3. Configurate the Neo4J-Server
* Source: http://docs.neo4j.org/chunked/stable/security-server.html](http://docs.neo4j.org/chunked/stable/security-server.html)
* Because the Neo4J-Server runs only under "localhost:7474" you need get access over the webinterface by using HTTP. Go to the directory:<br/>
`conf`
* If you don't have install the Nano-Editor:<br/>
`sudo apt-get install nano`
* Open the propertie-file<br/>
`sudo nano neo4j-server.properties`
* and uncommend the line `org.neo4j.server.webserver.address=0.0.0.0`, like this:<br/>
``` Bash
# http port (for all data, administrative, and UI access)
org.neo4j.server.webserver.port=7474

#let the webserver only listen on the specified IP. Default
#is localhost (only accept local connections). Uncomment to allow
#any connection.
org.neo4j.server.webserver.address=0.0.0.0
```
* After that you should be able to see the webinterface, running at:<br/> [http://giv-sitcomlab.uni-muenster.de:7474](http://giv-sitcomlab.uni-muenster.de:7474)