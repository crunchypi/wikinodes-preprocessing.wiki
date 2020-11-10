## 1: Why?
Continuation of [this page](preprocessingdata_genwikiapi.py): <br>
Now that we've got a way of pulling data from Wikipedia.com, the next question is *'where do we store everything?'*. Also, *'why?'* and *'how?'*. The reason for *why* wiki data has to be stored is simply because it will be pulled from a front-end down-the-line. Additionally, the stored articles will not be stand-alone; they will have to be compared and linked (due to the nature of this project) later on, and doing so completely in-memory is not an option (it's a lot of data). The point of this project is to visualise wiki data as a graph, so [Neo4j](https://neo4j.com/) seemed like an appropriate option -- and this file presents a way of communicating with that database.
<br>

___
## 2: Index.
**Note**, all functions are actually methods of Neo4jComm. Private methods will not be listed here.
- [class Neo4jComm(uri:str, usr:str, pwd:str)](#classNeo4jComm(uri:str,usr:str,pwd:str))
- [def clear(self, label:str=None) -> None](#defclear(self,label:str=None)->None)
- [def push_any_node(self, label:str, props:dict) -> None](#defpush_any_node(self,label:str,props:dict)->None)
- [def pull_any_node(self, label:str, props:dict) -> gen](#defpull_any_node(self,label:str,props:dict)->gen)
- [def pull_any_node_prop(self, label:str, props:dict, prop:str) -> list](#defpull_any_node_prop(self,label:str,props:dict,prop:str)->list)
- [def push_any_rel(self, v_label:str, w_label:str, e_label:str, v_props:dict, w_props:dict, e_props:dict) -> None](#defpush_any_rel(self,v_label:str,w_label:str,e_label:str,v_props:dict,w_props:dict,e_props:dict)->None)
- [def pull_any_rel(self, v_label:str, w_label:str, e_label:str, v_props:dict, w_props:dict, e_props:dict) -> list](#defpull_any_rel(self,v_label:str,w_label:str,e_label:str,v_props:dict,w_props:dict,e_props:dict)->list)
___
## 3: Examples.
**Note**: It is expected that neo4j is set up and started locally with default configs. Also the module named 'neo4j-driver' must be installed correctly (with pip3, perhaps).

Setup driver (connection, kinda):
```
from comm import Neo4jComm

n4jc = Neo4jComm(
    # // I believe this is the default address.
    uri='bolt://localhost:7687',
    # // This is the default Neo4j username.
    usr='neo4j',
    # // Default password.
    pwd='neo4j'
)
```

Create a node in the Neo4j db:
```
from comm import Neo4jComm

# // See the first example if this is unclear.
n4jc = Neo4jComm(...)

# // <label> is referring to labels in Neo4j db.
# // It's essentially helping with the db structure.
label = 'Person'

# // <props> are the properties we want for a node in
# // the db. The keys:vals in this dict will be
# // propName:propValue in the database.
props = {
    'name' : 'Jean-Luc Picard',
    'ship' : 'USS Enterprise',
    'title': 'Captain',
    'tea'  : 'Earl Gray, hot' 
}

# // Create node. This method will send this CQL
# // equivalent to the db: 
# //     "MERGE (_:Person {name:'Jean-Luc Picard', 
# //                       ship:'USS Enterprise', 
# //                       title:'Captain',
# //                       tea:'Earl Gray, hot'})"
# // Note; it is a 'merge' operation, so there won't
# // by any duplicates if the following method call
# // is executed twice:
n4jc.push_any_node(
    label=label,
    props=props
)


```


___
## 4: Expanded index.

#### class Neo4jComm(uri:str, usr:str, pwd:str)
#### def clear(self, label:str=None) -> None
#### def push_any_node(self, label:str, props:dict) -> None
#### def pull_any_node(self, label:str, props:dict) -> gen
#### def pull_any_node_prop(self, label:str, props:dict, prop:str) -> list
#### def push_any_rel(self, v_label:str, w_label:str, e_label:str, v_props:dict, w_props:dict, e_props:dict) -> None
#### def pull_any_rel(self, v_label:str, w_label:str, e_label:str, v_props:dict, w_props:dict, e_props:dict) -> list