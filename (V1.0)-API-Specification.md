#### Table of content

1. [GET all nodes](https://github.com/TobiTobsen92/IPED-Development/wiki/API-Specification)
2. [GET all information about one node](https://github.com/TobiTobsen92/IPED-Development/wiki/API-Specification)
3. [GET next node](https://github.com/TobiTobsen92/IPED-Development/wiki/API-Specification)<br/>
3.1 [GET next node to left side](https://github.com/TobiTobsen92/IPED-Development/wiki/API-Specification)<br/>
3.2 [GET next node straight ahead](https://github.com/TobiTobsen92/IPED-Development/wiki/API-Specification)<br/>
3.3 [GET next node to right side](https://github.com/TobiTobsen92/IPED-Development/wiki/API-Specification)<br/>

***

## 1. GET all nodes
**public**

### Request
Method | URL
-------|----
GET | nodes

### Response:

Status | Response | Values
-------|----------|-------
200 | {nodes:[{"id":"\<node-ID>",<br/>"url":"<url>",<br/> "gpsPosition":"<latitude,longitude>"}]} | INT<br/> STRING <br/>STRING
400 | {"error": ""} |
500 | {"error": "Something went wrong. Please try again later."}

## 2. GET all information about one node
**public**

### Request
Method | URL
-------|----
GET | nodes
id | INT

### Response:

Status | Response | Values
-------|----------|-------
200 | {node:[{"id":<id>"}]} | INT
400 | {"error": ""} |
500 | {"error": "Something went wrong. Please try again later."}