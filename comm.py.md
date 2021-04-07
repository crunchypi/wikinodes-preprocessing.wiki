## 1: Why?

The purpose of this repo is to insert Wikipedia articles into Neo4j, which makes it useful to have some code that can interface the driver. This is covered in this file.

___
## 2: Index.
**Note**, all points below are methods of Neo4jComm. Private methods will not be listed here (they have docstrings, though).
- [class Neo4jComm(uri:str, usr:str, pwd:str)](#class-neo4jcommuristr-usrstr-pwdstr)
- [def clear(self, label:str=None)-> None:](#def-clearself-labelstrnone--none)
- [def push_node(self, label:str, props:dict)-> None:](#def-push_nodeself-labelstr-propsdict--none)
- [def pull_node(self, label:str, props:dict): # -> list:](#def-pull_nodeself-labelstr-propsdict----list)
- [def pull_node_prop(self, label:str, props:dict, prop:str)-> list:](#def-pull_node_propself-labelstr-propsdict-propstr--list)
- [def push_rel(self, v_label:str, w_label:str, e_label:str, v_props:dict, w_props:dict, e_props:dict) -> None:](#def-push_relself-v_labelstr-w_labelstr-e_labelstr-v_propsdict-w_propsdict-e_propsdict---none)
- [def pull_rel(self, v_label:str, w_label:str, e_label:str, v_props:dict, w_props:dict, e_props:dict) -> list:](#def-pull_relself-v_labelstr-w_labelstr-e_labelstr-v_propsdict-w_propsdict-e_propsdict---list)
- [def create_ftindex(self, name:str, label:str, prop:str) -> None:](#def-create_ftindexself-namestr-labelstr-propstr---none)


___
## 3: Details.
**Note**: It is expected that neo4j is set up and started locally with default configs. Also the module named 'neo4j-driver' must be installed correctly (with pip3, perhaps).

---
#### class Neo4jComm(uri:str, usr:str, pwd:str)
This is simply the init method where a uri, username & password are specified and passed along to the underlying driver, which is instanced and set to self.

Example:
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

----
#### def clear(self, label:str=None)-> None:
This method simply removes all nodes with the specified label from neo4j (detach & delete operation).


----
#### def push_node(self, label:str, props:dict)-> None:
This method mirrors the specified 'props' dict onto a new node in the database, having the specified 'label' string as a label/namespace. It is a merge operation, meaning that duplicates will not exist.

Example:
```
from comm import Neo4jComm

# // This is covered further up.
n4jc = Neo4jComm(...)

# // <label> is referring to labels in Neo4j db (basically
# // namespace). It's essentially helping with the db structure.
label = 'Person'

# // <props> are the properties we want for a new node
# // in the db. The keys:vals in this dict will be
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
n4jc.push_any_node(label=label, props=props)

# // As mentioned earlier, this is a merge op, so
# // the line below will not create a new node.
n4jc.push_any_node(label=label, props=props)
```

----
#### def pull_node(self, label:str, props:dict): # -> list:
This method tried to retrieve one or more nodes from the db and return the data
in a list of dictionaries. This is an operation where more details/info in the 'props'
dict (arg) will give more accurate (i.e fewer) results.

Example:
```
from comm import Neo4jComm

# // Covered further up.
n4jc = Neo4jComm(...)

# // Block for creating a few nodes. This is
# // Covered further up.
label = 'Person'
p1 = {'name':'Picard', 'ship':'USS Enterprise' }
p2 = {'name':'Data',   'ship':'USS Enterprise' }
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

# // Here, the 'props' dict isn't accurate enough
# // to get only one result, as there are two nodes
# // that have 'USS Enterprise' contained in the
# // 'ship' property (Picard and Data).
r2 = n4jc.pull_any_node(
    label=label, 
    props={'ship':'USS Enterprise'}
)

# // As mentioned in the previous block,
# // the result should contain two nodes.
# // The point is that the responsibility
# // of providing enough data falls on a 
# // user of thismodule. 
print(len(r2))   # 2

# // Again, less data gives more results:
r3 = n4jc.pull_any_node(label=label, props={})
print(len(r3)) # // 3
```

----
#### def pull_node_prop(self, label:str, props:dict, prop:str)-> list:
This method is similar to [def pull_node(self, label:str, props:dict): # -> list:](#def-pull_nodeself-labelstr-propsdict----list) but differs by retrieving only properties, as opposed to complete nodes, which can be useful when dealing with a lot of data (efficiency purposes). As before, the 'label' is for specifying a Neo4j node label (namespace) and 'props' is used for node matching. The new parameter ('prop') indicated which exact property to retrieve.

Example:

```
from comm import Neo4jComm

# // Covered previously.
n4jc = Neo4jComm(...)

# // Block for creating a few nodes (covered
# // previously).
label = 'Shape'
p1 = {'name':'square',  'angles':'4' }
p2 = {'name':'triangle','angles':'5' }
p3 = {'name':'circle',  'angles':':<'}
for p in [p1, p2, p3]:
    n4jc.push_any_node(label=label, props=p)

# // The problem this method tries to solve is
# // to retrieve specific properties, as opposed
# // to complete nodes (for efficiency purposes).
r1 = n4j.pull_any_node_prop(
    label=label,
    # // Note empty dict for matching all nodes.
    props={},
    # // Only retrieve data in the 'angles' prop.
    prop='angles'
)

# // This result should be a list with all values 
# // associated with properties named 'angles',
# // contained in nodes with the specified label.
print(type(r1)) # list.
print(len(r1))  # 3
print(r1)       # ['4', '5', ':<']

# // Also, note that the 'more specific -> less data'
# // principle covered earlier (pull_any_node method)
# // still holds.
r2 = n4j.pull_any_node_prop(
    label=label,
    props={'name':'circle'},
    prop='angles'
)
print(len(r2)) # // 1
print(r2)      # // [':<']

```

----
#### def push_rel(self, v_label:str, w_label:str, e_label:str, v_props:dict, w_props:dict, e_props:dict) -> None:
This method attempts the following:
- match node(s) *v* (with 'v_label' as & 'v_props' as properties)
- match node(s) *w* (with 'w_label' as & 'w_props' as properties)
- create relationship(s) from *v* to *w*, with with 'e_label' as label and 'e_props' as properties (new data).

Note: As with [def pull_node(self, label:str, props:dict): # -> list:](#def-pull_nodeself-labelstr-propsdict----list), more detailed dictionaries in the arguments used for matching ('v_props' and 'w_props') will give more precise actions. Additionally, this is a merge operation (i.e running this method twice with the exact same arguments will only create one relationship/edge).

Example:

```
from comm import Neo4jComm

# // Covered previously.
n4jc = Neo4jComm(...)

# // Block for creating a few nodes (Covered
# // previously). 
label = 'Animal'
a1 = {'name':'wolf' }
a2 = {'name':'sheep'}
for a in [a1, a2]:
    n4jc.push_any_node(label=label, props=a)

# // Creating a link is done with the following
# // statement. Keep the 'less specific -> more data'
# // principle in mind.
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

# // Again, 'less specific -> more data'.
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

----
#### def pull_rel(self, v_label:str, w_label:str, e_label:str, v_props:dict, w_props:dict, e_props:dict) -> list:
Similar to [def push_rel(self, v_label:str, w_label:str, e_label:str, v_props:dict, w_props:dict, e_props:dict) -> None:](#def-push_relself-v_labelstr-w_labelstr-e_labelstr-v_propsdict-w_propsdict-e_propsdict---none) but retrieves nodes instead (so this method is *not* used to pull relationship data). The return is a list of dictionaries (unless there is no match) where all odd indexes are 'from nodes' and even indexes are 'to nodes'. 

Example:

```
from comm import Neo4jComm
# // Covered previously.
n4jc = Neo4jComm(...)

# // Block for creating a few nodes (Covered
# // previously). 
label = 'Animal'
a1 = {'name':'wolf' }
a2 = {'name':'sheep'}
for a in [a1, a2]:
    n4jc.push_any_node(label=label, props=a)

# // Block for linking nodes. Also covered
# // previously.
eats, e1 = 'EATS', {'extra':'data'}
n4jc.push_any_rel(
    v_label=label, v_props=a1,
    w_label=label, w_props=a2,
    e_label=eats,  e_props=e1
)

# // Pulling neo4j links is done with similar syntax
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

----
#### def create_ftindex(self, name:str, label:str, prop:str) -> None:
This method creates a fulltext index ([neo4j docs](https://neo4j.com/developer/kb/fulltext-search-in-neo4j/)) on the specified label and property, with the given name.