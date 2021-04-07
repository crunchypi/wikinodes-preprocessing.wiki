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
This simply returns a dict where keys are expected to be matched against values in 'sys.argv', while values consists of a list where [0] specifies whether or not an argument option is expected, while [1] specifies a task function (all functions in this file except this one and [def start():](#def-start)).

----
#### def inspect(arg_id, arg_val, state):
Used for debugging, specifically looking at the shared state passed into the 'state' arg.

----
#### def devhook(arg_id, arg_val, state):
Used for development. Experimentation/new features are first added there.

----
#### def titles(arg_id, arg_val, state):
Used with the '-titles' switch in the CLI, which uses the [articles.py](https://github.com/crunchypi/wikinodes-preprocessing/wiki/articles.py) module to load to load Wikipedia article titles (generator of strings) to the shared state ('state' arg). 'arg_val' is expected to be a path to a text file containing the aforementioned titles.

----
#### def wikiapi(arg_id, arg_val, state):
Used with the '-wikiapi' switch; it pulls the title generator ([def titles(arg_id, arg_val, state):](#def-titlesarg_id-arg_val-state)) out of the shared state and uses it with [wikiapi.py](https://github.com/crunchypi/wikinodes-preprocessing/wiki/wikiapi.py) ('arg_val' specifies subsearch recursion) to create a piped generator which returns ArticleData objects (covered in [typehelpers.py](https://github.com/crunchypi/wikinodes-preprocessing/wiki/typehelpers.py)). This piped generator is set in the shared state.

----
#### def neo4j(arg_id, arg_val, state):
Used with the '-neo4j' argument to setup the Neo4j driver interface covered in [comm.py](https://github.com/crunchypi/wikinodes-preprocessing/wiki/comm.py) and set it into the shared state ('state' arg). 'arg_val' is expected to be a string with 'uri,usr,pwd' format.

----
#### def createdb(arg_id, arg_val, state):
Used with the '-createdb' argument; it consumes the piped generator created with [def titles(arg_id, arg_val, state):](#def-titlesarg_id-arg_val-state) and [def wikiapi(arg_id, arg_val, state):](#def-wikiapiarg_id-arg_val-state) to insert wikipedia articles as nodes into Neo4j, using the driver interface from [def neo4j(arg_id, arg_val, state):](#def-neo4jarg_id-arg_val-state).

----
#### def link(arg_id, arg_val, state):
Used with the '-link' argument; it uses the Neo4j driver interface set up with [def neo4j(arg_id, arg_val, state):](#def-neo4jarg_id-arg_val-state) to link database nodes, using code from [linker.py](https://github.com/crunchypi/wikinodes-preprocessing/wiki/linker.py)

----
#### def start():
Entry point which keeps shared state and iterates through 'sys.argv' to find arguments (and arg options) that can be used with the task functions returned from [def cli_actions()-> dict:](#def-cli_actions--dict).