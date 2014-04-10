#### Table of content

1. GET all nodes
2. GET all information about one node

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
200 | {} |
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
200 | {nodes:[""]} |
400 | {"error": ""} |
500 | {"error": "Something went wrong. Please try again later."}