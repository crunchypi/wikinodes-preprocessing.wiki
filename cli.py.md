## 1: Why?

This command-line interface is created for orchestrating the other modules found in this repo.

___
## 2: Index.
- [def cli_actions()-> dict:](#def-cli_actions--dict)
- [def inspect(arg_id, arg_val, state):](#def-inspectarg_id-arg_val-state)
- [def devhook(arg_id, arg_val, state):](#def-devhookarg_id-arg_val-state)
- [def titles(arg_id, arg_val, state):](#def-titlesarg_id-arg_val-state)
- [def wikiapi(arg_id, arg_val, state):](#def-wikiapiarg_id-arg_val-state)
- [def neo4j(arg_id, arg_val, state):](#def-neo4jarg_id-arg_val-state)
- [def createdb(arg_id, arg_val, state):](#def-createdbarg_id-arg_val-state)
- [def link(arg_id, arg_val, state):](#def-linkarg_id-arg_val-state)
- [def start():](#def-start)

___
## 3: Details.

This CLI has a specific structure; [def start():](#def-start) is the entry point and reads 'sys.argv', of which keywords are retrieved iteratively and used as keys in the dict returned by [def cli_actions()-> dict:](#def-cli_actions--dict), where values are all the other functions listed above. Each of those functions accept identical parameters: the aforementioned key, an argument option (this may be None) and a shared state (dictionary).

----
#### def cli_actions()-> dict:
----
#### def inspect(arg_id, arg_val, state):
----
#### def devhook(arg_id, arg_val, state):
----
#### def titles(arg_id, arg_val, state):
----
#### def wikiapi(arg_id, arg_val, state):
----
#### def neo4j(arg_id, arg_val, state):
----
#### def createdb(arg_id, arg_val, state):
----
#### def link(arg_id, arg_val, state):
----
#### def start():