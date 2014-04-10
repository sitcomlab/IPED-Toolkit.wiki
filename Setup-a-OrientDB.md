# IPED - Setup OrientDB

## Table of Content
1. Preparation (Java)
2. Installing OrientDB
3. Creating User(s)
4. Creating a new Database

* * * 

## 1. Preparation (Java)
* Login in your server
* We can't use the Sun Java, we need to install the Oracle Version of Java
* Because there is a problem with the "add-apt-repository: command not found" we have to install a little package:<br/> `sudo apt-get install python-software-properties`
* The next step is to add the Java Repository<br/> `sudo add-apt-repository ppa:webupd8team/java`
* Update the package-list:<br/> `sudo apt-get update`
* Then install Java:<br/> `sudo apt-get install oracle-java7-installer`
* Finally check if everything is okay<br/> `java -version`
* and <br/> `javac -version`

## 2. Installing OrientDB
* (Source: [https://www.digitalocean.com/community/articles/how-to-install-and-use-orientdb-on-an-ubuntu-12-04-vps](https://www.digitalocean.com/community/articles/how-to-install-and-use-orientdb-on-an-ubuntu-12-04-vps))
* Go to your /HOME-Directory<br/> `cd`
* Clone the OrientDB Repository<br/> `sudo git clone https://github.com/orientechnologies/orientdb.git`
* Change to directory orientdb<br/> `cd orientdb`
* And install OrientDB with the command<br/> `sudo ant clean install`
* Finish the building with<br/> `cd ../releases/orientdb*`
* And go to the /bin-Directory<br/> `cd bin`
* Start the OrientDB with the command<br/> `./server.sh`

## 3. Creating User(s)
* (If you should not already downloaded the latest version of OrientDB to your computer do it and unzip it.)
* Search in the local files (orientdb-communtiy-1.7-rc2/config) for the file `orientdb-server-config.xml`
* Open it in random Editor and change the user element
* `<users>` <br/> `<user resources="*" name="root" password="QSDJQS7YDQSIODNL2NSJDKSdsjfkdshIQSUDBSQD" />` <br/> `<user resources="*" name="sitcomlab" password="#######"/>` <br/> `</users>`
* Save and upload the file via FTP to the right server-directory and overwrite the file.

## 4. Creating a new Database
* If everything is okay, you should be able to use the GUI in your browser. Go to:<br/> [giv-sitcomlab.uni-muenster.de:2480](giv-sitcomlab.uni-muenster.de:2480)
* A popup should open and ask you for authentication
* Login with:
** Account: `sitcomlab`
** Password: `#######`
* Database: CREATE NEW DATABASE
** Name: `IPED-TEST`
** Type: `graph`
** Storage type: `plocal`
** User: `sitcomlab`
** Password: `#######`
* If you created the new database, it should show up in the dropdown-list
* Select it and login into it
