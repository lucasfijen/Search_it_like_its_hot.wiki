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

If no timeframe is given, the results of the given year are returned.<br>
<b> Example query:</b> DATE after 2010 (this will return all the results for the year 2011 and later)

### Filtering on category
It's also possible to choose one, multiple or exclude categories. This can be done by the query: 
'CATEGORY [(optional not) (categoryname)]^+'<br>
Multiple categories can be put behind eachother, and optionally split with an 'and' or 'or'. A whitespace is normally considered as an seperator for different categories. If a not is written, only the categorie directly behind it is negated, and will be excluded from the results. If all given categories are negated, all categories will be searched except the ones negated. 

<b>Example query:</b> CATEGORY christianity not 3dprinting cooking and math (will result into the categories christianity, cooking and math beeing searched. 

### Increase results size
Standard the search engine only returns the 10 best results. However this size can be increased by the query: 'SIZE [number]'.<br> <b>Example query:</b> SIZE 100 (will return the 100 best results).

### Show Wordclouds
In this search engine wordclouds for each results can be created. For more information about our implementation of the wordclouds: [[Wordcloud|wordcloud]]. These can be shown by the command: SHOWCLOUD

### Examples Advanced Search Queries
These are two examples of combined advanced search queries:<br>
- father of jesus CATEGORY not movies christianity DATE 2010 SIZE 100<br>
> This will return the results for query 'father of jesus' in the category christianity for the year 2010 and returns the 100 best results.

- bake an egg CATEGORY not cooking DATE before 2015<br>
> This will return the results for the query 'bake an egg' in all categories except cooking for the year 2015 and earlier.

### Faceted Search
So these advanced functions can be used as faceted search. Ones a search has been performed but the results need to be more specific, one can simply add one of the above mentioned functions to the query. These will make the results more specific. We choose to conclude this faceted in the search bar as we prefered a more minimalistic page for our search engine. <i>"The simples things are often the truest"</i> (Richard Bach, 1936).