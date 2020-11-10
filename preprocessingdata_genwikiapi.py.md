## 1: Why?
Continuation of [this page]((preprocessingdatagenarticlespy)): <br>
At this point we have names of wikipedia articles, but how do we use them to fetch data from wikipedia? There are a number of ways, actually, but this project uses [this external python pkg](https://github.com/goldsmith/Wikipedia) because it seems popular and straight-forward.


___
## 2: Index.

(private funcs are ignored)
- [class ArticleData(name:str, url:str, content_raw:str, links:list, html:str)](#classArticleData(name:str,url:str,content_raw:str,links:list,html:str))
- [def pull_articles(names:list) -> Generator[ArticleData]](#defpull_articles(names:list)->Generator[ArticleData])

___
## 3: Examples.

```
import wikiapi

# // Any list of article names. They should 
# // exist, though, as opposed to these (
# // my creativity subsystem is disabled).
my_article_names = ['some', 'article', 'names']

# // <gen> will be a generator which hopefully
# // contains ArticleData objects. 'hopefully'
# // because it's naturally not guaranteed that
# // the names in <my_article_names> are real.
# // If an article name doesn't exist on 
# // Wikipedia.com, then this func will re-try 
# // a few times to find a best match. If nothing
# // is found, then this generator can contain
# // <None>
gen = wikiapi.pull_articles(names=my_article_names)
first = next(gen)

# // If the first article in <my_article_names>
# // is real, then this printout will be 'ArticleData'
print(type(first))

# // Article name.
print(first.name)

# // Real URL to that article.
print(first.url)

# // Content of that article. Note,
# // it's kinda not 'raw'. 
print(first.content_raw)

# // All links found in this article.
print(first.links)

# // HTML, this is actually raw but yeah..
print(first.hml)

```


___
## 4: Expanded index.

#### class ArticleData(name:str, url:str, content_raw:str, links:list, html:str)
```
class ArticleData:
    'Used for typehints'
    def __init__(self, name:str, url:str, 
                    content_raw:str, links:list, html:str):
        self.name = name
        self.url = url
        self.content_raw = content_raw
        self.links = links
        self.html = html

        # // Vars below are meant to be filled 
        # // down-the-line.

        self.content_clean = ""     # // Cleaned content.raw
        self.topics_prelinked = []  # // Topic assignment.
        self.topics_autolinked = [] # // Topic assignment.
```

#### def pull_articles(names:list) -> Generator[ArticleData]
```

def pull_articles(names:list): # // -> Generator
    ''' Use a list of article <names> to create
        and return a generator which pulls
        articles from wiki (API) and gives them
        as ArticleData instances.
    '''
```