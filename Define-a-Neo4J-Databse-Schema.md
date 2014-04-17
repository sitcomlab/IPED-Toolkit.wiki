#### Table of Content
1. Creating Nodes
2. Creating Relationships

* * * 

## 1. Creating Nodes
(for testing)
* Creating Nodes
```
create (v:Video {id: 1, gps: "51.9634296,7.6178207", url: "media/video/task_01"})
create (v:Video {id: 2, gps: "51.9634288,7.6189278", url: "media/video/task_02"})
create (v:Video {id: 3, gps: "51.9633794,7.6208476", url: "media/video/task_03"})
create (v:Video {id: 4, gps: "51.9627494,7.6201791", url: "media/video/task_04"})
```

* Check out the created nodes<br/>
`match (i:Video) return i`


## 2. Creating Relationships
(for testing)
* Creating Relationships
```
match (v:Video) where v.id = 1 match (q:Video) where q.id = 2 create (v)-[:related]->(q)
match (v:Video) where v.id = 1 match (q:Video) where q.id = 2 create (q)-[:related]->(v)
match (v:Video) where v.id = 1 match (q:Video) where q.id = 4 create (v)-[:related]->(q)
match (v:Video) where v.id = 1 match (q:Video) where q.id = 4 create (q)-[:related]->(v)
```