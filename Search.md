## Basic Search

The basic function of searching for a query through text is done with the multi_match function in elasticsearch.
With this function we can search for words in multiple fields and assign a weight to the fields. We have decided to make the title of the question a bit more important and the comments less imported.


## Advanced Search

### Filtering on date
We are able to filter on date by adding to the query: 'DATE [from/since/after/before/until/in] [year]'
Filter on date (before, after, during), exclude, category, size, 

### Filtering on category
We are able to filter on category by adding to the query: 'CATEGORY (NOT) [category name]'

### Filtering on exclusion
We are able to exclude terms by adding to the query: 'EXCLUDE [term]'
This means that the term may not occur in the document

### Filtering on about of returned documents
We are able to select how many documents we get returned by adding to the query: 'SIZE [number of documents to return]'




Advanced search. Let a user be able to search in several fields, also in several fields simulteanously. Queries like "return articles with a title about XXX and which are about YYY in the period ZZZ" should be possible.