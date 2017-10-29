When a search if made a timeline will appear beneath the searchbar. In this timeline the amount of results per month are shown.  

[[https://github.com/lucasfijen/Search_it_like_its_hot/blob/master/presentatie/hitsovertime.jpg|alt=hits_over_time]]

This timeline is made by using the aggregation function in Elasticsearch. This function makes it so the query doesn't only return the results but also returns some stats. 
The aggregation function is activated by adding:

"aggs" : {<br>
	        "hits_over_time" : {<br>
	            "date_histogram" : {<br>
	                "field" : "creation_date",<br>
	                "interval" : "month"<br>
	            }<br>
	        },<br>
	        "found_categories":{<br>
	        		"terms": {"field": "categorie", "size": 1000}<br>
	        }<br>
	    }<br>

to the query.

This will return a dictionary with months as keys and amount of results as values.
Then a timeline graph is made using JSchart.