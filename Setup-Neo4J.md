#### Table of Content
1. Installing Java 7
2. Installing Neo4J
3. Creating User(s)
4. Creating a new Database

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
* 
* 
* 


## 3. Configurate the Neo4J-Server
* Source: http://docs.neo4j.org/chunked/stable/security-server.html](http://docs.neo4j.org/chunked/stable/security-server.html)
* Because the Neo4J-Server runs only under "localhost:7474" you need get access over the webinterface by using http. Go to the directory:<br/>
`conf`
* If you don't have install the Nano-Editor:<br/>
`sudo apt-get install nano`
* Open the propertie-file<br/>
`sudo nano neo4j-server.properties`
* and uncommend the following line:<br/>
```
# http port (for all data, administrative, and UI access)
org.neo4j.server.webserver.port=7474

#let the webserver only listen on the specified IP. Default
#is localhost (only accept local connections). Uncomment to allow
#any connection.
#org.neo4j.server.webserver.address=0.0.0.0
```


## 4. Creating User(s)
* (If you should not already downloaded the latest version of OrientDB to your computer do it and unzip it.)
* Search in the local files (orientdb-communtiy-1.7-rc2/config) for the file `orientdb-server-config.xml`
* Open it in random Editor and change the user element<br/>
```xml
<users>
	<user resources="*" name="root" password="#######" />
	<user resources="*" name="sitcomlab" password="#######"/>
</users>
```
* Save and upload the file via FTP to the right server-directory and overwrite the file.

## 5. Creating a new Database
* If everything is okay, you should be able to use the GUI in your browser. Go to:<br/> [giv-sitcomlab.uni-muenster.de:2480](giv-sitcomlab.uni-muenster.de:2480)
* A popup should open and ask you for authentication
* Login with:
	* Account: `sitcomlab`
	* Password: `#######`
* Database: CREATE NEW DATABASE
	* Name: `IPED-TEST`
	* Type: `graph`
	* Storage type: `plocal`
	* User: `sitcomlab`
	* Password: `#######`
* If you created the new database, it should show up in the dropdown-list
* Select it and login into it
