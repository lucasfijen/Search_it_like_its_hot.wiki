## Basic Search

The basic function of searching for a query through text is done with the multi_match function in elasticsearch.
With this function we can search for words in multiple fields and assign a weight to the fields. We have decided to make the title of the question a bit more important and the comments less imported.

[[https://github.com/lucasfijen/Search_it_like_its_hot/blob/master/presentatie/basic_search.gif|alt=basic]]

## Advanced Search

[Advanced Search](https://youtu.be/4vnu6fvG9N4)
U can also give a more advanced query by adding keywords.

### Filtering on date
We are able to filter on date by adding to the query: 'DATE [from/since/after/before/until/in] [year]'
Filter on date (before, after, during), exclude, category, size, 

### Filtering on category
We are able to filter on category by adding to the query: 'CATEGORY (NOT) [category name]'

### Filtering on about of returned documents
We are able to select how many documents we get returned by adding to the query: 'SIZE [number of documents to return]'
