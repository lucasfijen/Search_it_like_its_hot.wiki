## Basic Search

The basic function of searching for a query through text is done with the multi_match function in elasticsearch.
With this function we can search for words in multiple fields and assign a weight to the fields. We have decided to make the title of the question a bit more important and the comments less imported.

[Video demonstration of our basic search](https://www.youtube.com/watch?v=YyAB-JA_TPg)

## Advanced Search

From there we upgraded this basic searchbar to a more advanced one. By adding specific keywords and queries, it is possible to search in more specific. If the results need more specific results, one can simply add a query to, for example, search before a specific year.

[A Video demonstration of the advanced search functions](https://youtu.be/4vnu6fvG9N4)

The following queries can placed in random order, behind the actual query. Common rule is, if one of the advanced queries is not well formulated, it will just skip that part of the query and give results without a filter for that filtering-category.

### Filtering on date
It's possible to set a timeframe-filter for the results. This can be done by the syntax: 'DATE (optionally timeframe) [year]'.
The optional timeframe functions are:
- before: exclusive before
- until: inclusive before
- in: only returns for the given year
- from/since: inclusive from given date
- after: exclusive from given date

If no timeframe is given, the results of the given year are returned.
<b> Example query:</b> DATE after 2010 (this will return all the results for the year 2011 and later)

### Filtering on category
It's also possible to choose one, multiple or exclude categories. This can be done by the query: 
'CATEGORY ((optional not) (categoriename))$^+$
We are able to filter on category by adding to the query: 'CATEGORY (NOT) [category name]'

### Filtering on about of returned documents
We are able to select how many documents we get returned by adding to the query: 'SIZE [number of documents to return]'
