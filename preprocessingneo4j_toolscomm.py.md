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

Retrieve node from neo4j:
```
from comm import Neo4jComm

# // See the first example if this is unclear.
n4jc = Neo4jComm(...)

# // Block for creating a few nodes. See the 
# // second example if this is unclear.
label = 'Person'
p1 = {'name':'Picard', 'ship':'USS Enterprise' }
p2 = {'name':'Will',   'ship':'USS Enterprise' }
p3 = {'name':'Q',      'ship':'He kinda floats'}
for p in [p1, p2, p3]:
    n4jc.push_any_node(label=label, props=p)

# // The trick with pulling data is to specify
# // as much info as possible. Since <p1> is 
# // unique and it is passed entirely here,
# // then that's exactly what neo4j will return.
r1 = n4jc.pull_any_node(label=label, props=p1)

print(type(r1))  # list
print(len(r1))   # 1
print(r1[0]==p1) # true

# // Consider this; what if the query wasn't
# // specific enough?
r2 = n4jc.pull_any_node(
    label=label, 
    props={'ship':'USS Enterprise'}
)

# // We specified a 'ship' property which
# // is shared between two nodes, so the 
# // result <r2> will contain those two
# // nodes. Therefore, the responsibility
# // of providing enough data falls on a 
# // user of the <Neo4jComm> module. 
print(len(r2))   # 2


# // Again, less data gives more results:
r3 = n4jc.pull_any_node(label=label, props={})
print(len(r3)) # // 3

```

Retrieve node _props_ from neo4j:
```
from comm import Neo4jComm

# // See the first example if this is unclear.
n4jc = Neo4jComm(...)

# // Block for creating a few nodes. See the 
# // second example if this is unclear.
label = 'Shape'
p1 = {'name':'square',  'angles':'4' }
p2 = {'name':'triangle','angles':'5' }
p3 = {'name':'circle',  'angles':':<'}
for p in [p1, p2, p3]:
    n4jc.push_any_node(label=label, props=p)

# // The problem this method tries to solve is
# // to retrieve specific properties. We could 
# // have used the method from the previous
# // example ('pull_any_node') and then extracted
# // each property that way, but consider this:
# // what if each node is 5mb in size and there
# // are 10^5 nodes in the db? The amount of 
# // data to send over the network is unreasonable
# // if we only want one property with a relatively
# // small size.
r1 = n4j.pull_any_node_prop(
    label=label,
    # // Note empty dict.
    props={},
    prop='angles'
)

# // This result should be a list with all values 
# // associated with properties named 'angles',
# // contained in nodes with the specified label.
print(type(r1)) # list.
print(len(r1))  # 3
print(r1)       # ['4', '5', ':<']

# // Also, note that the 'less specific -> more data'
# // principle mentioned in the previous example 
# // block still holds.
r2 = n4j.pull_any_node_prop(
    label=label,
    props={'name':'circle'},
    prop='angles'
)
print(len(r2)) # // 1
print(r2)      # // [':<']

```

Create relationships/links.

```
from comm import Neo4jComm

# // See the first example if this is unclear.
n4jc = Neo4jComm(...)

# // Block for creating a few nodes. See the 
# // second example if this is unclear.
label = 'Animal'
a1 = {'name':'wolf' }
a2 = {'name':'sheep'}
for a in [a1, a2]:
    n4jc.push_any_node(label=label, props=a)

# // Creating a link is done with the following
# // statement. Keep the principle mentioned
# // earlier (third example) in mind: 
# //       'less specific -> more data'
n4jc.push_any_rel(
    # // Specify label & props for node no. 1.
    v_label=label,
    v_props=a1,
    # // Specify label & props for node no. 2.
    w_label=label,
    w_props=a2,
    # // Specify what the relationship should
    # // be. This data will be created. Note
    # // the naming convention, it's what the
     # // Neo4j folks recommend.
    e_label='EATS',
    e_props={'extra':'data'}
)

# // The statement above will create a link
# // such that (v)-[e]->(w), using the 'merge'
# // operation. The Neo4j equivalent will be:
# // " 
# //    MATCH 
# //          (v:Animal {name:"wolf"}),
# //          (w:Animal {name:"sheep"})
# //    MERGE 
# //         (v)-[_:EATS {extra:"data"}]->(w)
# // "

# // It must be stressed: 
# //    'less specific -> more data'.
# // So using the following statement will
# // create (v)-[e]->(w) AND (w)-[e]->(v).
n4jc.push_any_rel(
    v_label=label,
    v_props={},

    w_label=label,
    w_props={},

    e_label='EATS',
    e_props={'extra':'data'}
)
```


Retrieve relationships (only nodes are returned at 
the moment (201110))
```
from comm import Neo4jComm

# // See the first example if this is unclear.
n4jc = Neo4jComm(...)

# // Block for creating a few nodes. See the 
# // second example if this is unclear.
label = 'Animal'
a1 = {'name':'wolf' }
a2 = {'name':'sheep'}
for a in [a1, a2]:
    n4jc.push_any_node(label=label, props=a)

# // Block for linking nodes. See the previous
# // example if this is not clear.
eats, e1 = 'EATS', {'extra':'data'}
n4jc.push_any_rel(
    v_label=label, v_props=a1,
    w_label=label, w_props=a2,
    e_label=eats,  e_props=e1
)

# // Pulling neo4j labels is done with similar syntax
# // as pushing. Actually, the arguments are the same:
# // (Again: 'less specific -> more data')
res = n4jc_pull_any_rel(
    v_label=label, v_props=a1,
    w_label=label, w_props=a2,
    e_label=eats,  e_props=e1
)

# // The result is a linear list of dictionaries 
# // representing _nodes_. The trick here is that
# // the sequence matters -- specifically; each
# // odd index is a 'from-node' and each even
# // index is a 'to-node'. For example, if 
# // the result is [a,b,a,c], then it is true that
# // (a)->(b) and (a)->(c) is in the db.
print(len(res)) # // 2
print(res)      # // [{'name':'wolf' },{'name':'sheep'}]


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