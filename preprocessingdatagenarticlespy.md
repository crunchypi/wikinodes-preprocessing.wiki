## 1: Why?
This project relies on Wikipedia articles, but which ones? An option was to use the list created graciously by the folks who made [Wikipedia for Schools](http://schools-wikipedia.org/) because it is fairly small (manageable) and is sorted by topics. But how do we obtain those articles and use them for this project? The boring option is to create a simple list in a text file by manually copy-pasting each article name. This is naturally tedious and there must be a better alternative, such as copy-pasting in bulk. Yes, it is still a bit tedious but more ethical than web-scraping...So if article names are copy-pasted in bulk into a local text file, how is everything imported neatly into Python while preserving associated topics? The answer is; with this file :]
<br>

**Note:** to be able to parse a file described above, a certain structure has to be defined. There are three rules:
- '#' is reserved for comments.
- '[TOPIC=abc]' denotes where a topic of name 'abc' starts. Everything from thi marker, until the next, will be interpreted as article names.
- Article names are separated by tabs ('\n') because that's the format of the wikipedia for schools site. This can be changed in the function named 'load_articles(...)' listed further down this page.
<br>

Example of file to parse:
```
# Some very important comment.

[TOPIC=Reasonable Animals]
dogs    porcupines    duckbill platypus

[TOPIC=Spooky Animals]
cats    cyclops shark    corona bats
```


___
## 2: Index.
- [class ArticleList(topic:str, article_names:list)](#classArticleList(topic:str,article_names:list))
- [def load_articles(path:str, delimiter:str='\t')-> Gen[ArticleList]](#defload_articles(path:str,delimiter:str='\t')->Gen[ArticleList])
___
## 3: Examples.

```
import articles

# // Path to where the file is. Note:
# // for this example, this file is 
# // identical to the example given
# // further up.
path_to_articles_file = './data/something.txt'

# // This variable will be a generator containing
# // articles.ArticleList objects.
gen = articles.load_articles(path=path_to_articles_file)

# // Load first object.
first = next(gen)

# // Printout will be 'Reasonable Animals'
print(first.topic)

# // Will be ['dogs', 'porcupines', 'duckbill platypus'].
# // Note that this list is a _single_ line in
# // <path_to_articles_file>
print(first.article_names)

```



___
## 4: Expanded index.

#### class ArticleList(topic:str, article_names:list)
```
class ArticleList:
    'Used for typehinting'
    def __init__(self, topic:str, article_names:list):
        self.topic = topic
        self.article_names = article_names
```

#### def load_articles(path:str, delimiter:str='\t')-> Gen[ArticleList]
```
def load_articles(path:str, delimiter:str='\t'): # // -> gen
    ''' Returns a generator which pulls content from
        <path> and gives ArticleList objects. The file
        at <path> is expected to have a very specific
        format:
            -   '#' are ignored lines, used for commenting
            -   '[TOPIC=XYZ]' denotes topic start and end.
                Everything below this notation should be
                a list of article names -- they will be
                assigned to the current topic.
        <delimiter> is used to specify how copypaste topics
        are separated.
    '''
```
