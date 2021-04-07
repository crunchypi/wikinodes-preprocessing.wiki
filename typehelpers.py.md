## 1: Why?

Perhaps slightly misleading filename, 'typehelpers' is used to keep some namings (related to types and properties in the database) centralized. The index section on this page was left out because the module is only used for specifications.

## 3: Details.

- 'db_spec_wikidata_label' specified the label/namespace for nodes which represent Wikipedia articles in the database.
- 'db_spec_wikidata_link' specifies the label/namespace for *links/edges* between nodes (previous point).
- 'db_spec_fulltext_index' specified the name for fulltext indexing (mentioned in the [comm.py](https://github.com/crunchypi/wikinodes-preprocessing/wiki/comm.py#def-create_ftindexself-namestr-labelstr-propstr---none) module).
- ArticleData (class) acts as a named dictionary, intended for passing around Wikipedia articles.