#### Table of Content
1. The Graph
2. Creating Nodes
3. Creating Relationships

* * * 

**Attention: All data are just data for testing**

## 1. The Graph
![testgraph](https://raw.githubusercontent.com/TobiTobsen92/IPED-Development/master/wiki/testgraph.png?token=5202984__eyJzY29wZSI6IlJhd0Jsb2I6VG9iaVRvYnNlbjkyL0lQRUQtRGV2ZWxvcG1lbnQvbWFzdGVyL3dpa2kvdGVzdGdyYXBoLnBuZyIsImV4cGlyZXMiOjEzOTg4NTMyNTZ9--608baf4795096919e643653d20989d17139c22cb "Testgraph")

## 2. Creating Nodes
* Source: [http://docs.neo4j.org/chunked/2.0.2/cypherdoc-create-nodes-and-relationships.html](http://docs.neo4j.org/chunked/2.0.2/cypherdoc-create-nodes-and-relationships.html)
* Creating Nodes
```
create (v:Video {id: 1, gps: "51.9634296,7.6178207", url: "media/video/task_01"})
create (v:Video {id: 2, gps: "51.9634288,7.6189278", url: "media/video/task_02"})
create (v:Video {id: 3, gps: "51.9633794,7.6208476", url: "media/video/task_03"})
create (v:Video {id: 4, gps: "51.9627494,7.6201791", url: "media/video/task_04"})
```

* Check out the created nodes<br/>
`match (i:Video) return i`


## 3. Creating Relationships
* Creating Relationships
* For the 1st node:
```
match (v:Video) where v.id = 1 match (q:Video) where q.id = 2 create (v)-[:related]->(q)
match (v:Video) where v.id = 1 match (q:Video) where q.id = 4 create (v)-[:related]->(q)
```
* For the 2nd node:
```
match (v:Video) where v.id = 2 match (q:Video) where q.id = 1 create (v)-[:related]->(q)
match (v:Video) where v.id = 2 match (q:Video) where q.id = 3 create (v)-[:related]->(q)
```
* For the 3rd node:
```
match (v:Video) where v.id = 3 match (q:Video) where q.id = 2 create (v)-[:related]->(q)
match (v:Video) where v.id = 3 match (q:Video) where q.id = 4 create (v)-[:related]->(q)
```
* For the 4th node:
```
match (v:Video) where v.id = 4 match (q:Video) where q.id = 3 create (v)-[:related]->(q)
match (v:Video) where v.id = 4 match (q:Video) where q.id = 1 create (v)-[:related]->(q)
```