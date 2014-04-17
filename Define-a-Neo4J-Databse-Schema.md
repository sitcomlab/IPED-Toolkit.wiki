#### Table of Content
1. Creating Nodes

* * * 

## 1. Creating Nodes
(Testnodes)
* Creating Nodes
```
create (v:Video {id: 1, gps: "51.9634296,7.6178207", url: "media/video/task_01"})
create (v:Video {id: 2, gps: "51.9634288,7.6189278", url: "media/video/task_02"})
create (v:Video {id: 3, gps: "51.9633794,7.6208476", url: "media/video/task_03"})
create (v:Video {id: 4, gps: "51.9627494,7.6201791", url: "media/video/task_04"})
```

* Check out the created nodes
`match (i:Video) return i`