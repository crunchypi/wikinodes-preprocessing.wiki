## 1: Why?

The end goal of the CLI (found at root/cli.py) is to populate Neo4j(db) but where does the data come from? First, titles of Wikipedia articles are pulled from a local text file (which is done using this module), then those titles are used to pull data from the Wikipedia API (covered in [this](wikiapi.py) page). As such, this module is very simple -- it just reads text from a text file, using a generator.

___
## 2: Index.
- [```def load_titles(path:str, delimiter:str='\n'): # // -> gen```](####load_titles)
___
## 3: Examples.

#### load_titles
This func accepts the following: 'path' of type string; 'delimiter' of type string with '\n' as default value. The return is a generator which is intended to iterate through Wikipedia article titles found in 'path'. Note, this func has a few hardcoded conditions for skipping lines in the specified file, namely empty lines (with length of 0), lines starting with '#' (comments) and lines consisting of '\n'.

<br>
For example, let's assume there exists a file named 'f.txt', containing the following content:

```
# some comment

some
text
here
```

If that is the case, then this example is valid:

```
# ... import of this module, aliased as 'titles'

path_to_titles = 'f.txt'
_ = [title for title in titles.load_titles(path=path_to_titles)] # will be ['some', 'text', 'here']

```



