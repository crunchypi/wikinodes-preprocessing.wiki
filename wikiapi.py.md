## 1: Why?

As mentioned at the top of [this](https://github.com/crunchypi/wikinodes-preprocessing/wiki/articles.py) page, the end-goal of this repo is to populate Neo4j with data from Wikipedia. The aforementioned page described how titles are loaded into the program, while this page described how titles are used to fetch the actual articles (using the 'wikipedia' dependency/module).

___
## 2: Index.
- [```def __pull(title:str, ttl=5)-> WikipediaPage:```](#def-__pulltitlestr-ttl5--wikipediapage)
- [```def pull_articles(titles:list, subsearch:int=0): # // -> Gen```](#def-pull_articlestitleslist-subsearchint0-----gen)
___
## 3: Details.

#### def __pull(title:str, ttl=5)-> WikipediaPage:
This func is used to actually contact the Wikipedia API and return 'WikipediaPage' objects (Note, the return may be None if the 'title' argument doesn't match any real Wikipedia article), which is an external type that is imported from the 'wikipedia' module/dependency. 'ttl' is used for recursion because the dependency ('wikipedia') might do approximations, so a couple re-tries might be required. This func is meant to be used from the next [func below](#def-pull_articlestitleslist-subsearchint0-----gen) so I won't add an example here.

#### def pull_articles(titles:list, subsearch:int=0): # // -> Gen
Return is a generator which gives objects of type 'ArticleData' (imported) or None. The 'titles' list is expected to contain a list of valid Wikipedia article title strings and is used to pull actual articles from Wikipedia recursively (possible because each article contains information about other articles). 

For example, suppose there exists an article named 'Cat' on Wikipedia, which contains hyperlinks to other articles named 'Claws', 'Ouch' and 'Whiskers' (only these three and nothing else). If that is the case, then the following example is valid:
```
# ... importing this module with 'w' as alias.

# The line below will create a list of 'ArticleData' objects, where:
# - data[0].title is 'Cat'
data = [ad for ad in w.pull_articles(['Cat'], subsearch=0)]

# The line below will create a list of 'ArticleData' objects, where:
# (Note, there is more data now because argument 'subsearch'=1)
# - data[0].title is 'Cat'
# - data[1].title is 'Claws'
# - data[2].title is 'Ouch'
# - data[3].title is 'Whiskers'
data = [ad for ad in w.pull_articles(['Cat'], subsearch=1)]
```

