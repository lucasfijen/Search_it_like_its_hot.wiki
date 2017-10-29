Requirements

Each of the following points must be addressed. Create a seperate page on the wiki for each point. Make sure these pages can be found from the menu of your wiki. Explain what you did, and exemplify with links to screenshots/a working system.

    Search as we know it from Google. Give a result page (SERP), with links to the documents and some description of each hit.
    Advanced search. Let a user be able to search in several fields, also in several fields simulteanously. Queries like "return articles with a title about XXX and which are about YYY in the period ZZZ" should be possible.
    Do one of the following:
        Represent the hits of a query with a wordcloud of 25-50 informative words. The wordcloud should somehow summarise what the collection has to say about the query. You may think of these words as words that you could add to the query in order to improve recall (blind relevance feedback/query expansion).
        Represent each document with a word-cloud. 

    You can use several techniques to get rid of high frequency, but meaningless words: of course IDF, but also mutual information (see 13.5.1), or of course the technique from the paper by Kaptein et al on wordclouds. </li>
    Give next to a traditional list of results, a timeline in which you indicate how many hits there are over time.
    Provide Faceted Search next to the traditional list of results. For the "Reuters" collection, use the Category information as facet values.
    Evaluate your results Let 2 persons assess the relevancy of the top 10 documents for 5 different queries. Compute Cohen's kappa. Determine the average precision at 10 for your system based on these 5 queries, and the two relevance assesments. Also plot the P@10 (for both judges) for each query, showing differences in hard and easy queries.
    Describe clearly how you solved differences in judgements.
    Create your queries in the following format:

    <topic number="6"  >
        <query>kcs</query>
        <description>Find information on the Kansas City Southern railroad.
        </description>

    </topic>

    <topic number="16"  >
        <query>arizona game and fish</query>
        <description>I'm looking for information about fishing and hunting
        in Arizona.
        </description>
    </topic>

    So, both provide the actual query, and a description of the information need that was behind the query.
    Give a small set of clear guidelines for judging the results, and let your judges follow these guidelines.
    It is far more interesting to have difficult queries (both for the search engine and for the judges) than to have queries on which all ten retrieved documents are relevant. So, try to create a good list of information needs.
    Change the ranking of your system, compute the average precision at 10 using your 5 queries, compare the results to your old system, and EXPLAIN what is going on.
