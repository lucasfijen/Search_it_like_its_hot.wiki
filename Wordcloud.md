Do one of the following:
1. Represent the hits of a query with a wordcloud of 25-50 informative words. The wordcloud should somehow summarise what the collection has to say about the query. You may think of these words as words that you could add to the query in order to improve recall (blind relevance feedback/query expansion).
2. Represent each document with a word-cloud.

Our choice has been to download the package wordcloud using pip, thus option two. From the github page https://github.com/amueller/word_cloud it has been pretty straightforward to implement the package. So we preprocessed our documents, henceforth to be called results. Thus, getting first all the text elements from each result datastructure, i.e. query,answers and accepted anwswers fields. Those strings are then concataned in one big string. But not every query has an accepted answers field so, we wrap a try and catch around it. So after all preprocessing we use wordcloud to generate the cloud and write it to the file. The final step is to return a html element of the cloud to be included with each result.

Example of a wordcloud of the collection of documents with topic 3D-Printing

[[https://github.com/lucasfijen/Search_it_like_its_hot/blob/master/presentatie/wordcloud.jpg|alt=wordcloud]]
[[https://github.com/lucasfijen/Search_it_like_its_hot/blob/master/presentatie/wordcloud.jpg]]