## 1: Why?

When data is fetched from the Wikipedia API ([covered here](https://github.com/crunchypi/wikinodes-preprocessing/wiki/wikiapi.py)) and inserted as nodes into the Neo4j graph db (using the [comm.py](https://github.com/crunchypi/wikinodes-preprocessing/wiki/comm.py) module from the CLI), it would be useful to link the aforementioned nodes -- that is done using the code described on this page. 

https://github.com/crunchypi/wikinodes-preprocessing/wiki/comm.py
___
## 2: Index.
- [def link(n4jcomm:Neo4jComm, title_key:str, hlink_key:str):](#def-linkn4jcommneo4jcomm-title_keystr-hlink_keystr)

___
## 3: Details.

#### def link(n4jcomm:Neo4jComm, title_key:str, hlink_key:str):
Uses a Neo4j driver interface ('n4jcomm' argument of type Neo4jComm, imported from [here](https://github.com/crunchypi/wikinodes-preprocessing/wiki/comm.py)) to get the titles from all nodes in the database (title property specified by 'title_key' arg). These titles are used to retrieve the Nodes they represent and connect them to other nodes that are referenced in embedded hyperlink lists (property is specified with the 'hlink_key' arg). In other words; For all wiki nodes N, find titles T that are referenced in N, then connect (N)-[HYPERLINKS]->(all nodes in the databases that are mentioned in T).

Example:
Assume there are two nodes in the database, V and W, where V mentions W by title (prop specified with 'title_key') in its list of hyperlinks (prop specified with 'hlink_key' arg), but not the other way around. This procedure call will then create a connection from V to W. 
