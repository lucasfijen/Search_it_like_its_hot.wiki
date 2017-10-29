Our 5 queries for which we tested our search engine of Stack Exchange:

	<topic number="1">
		<query>Is masturbation a sin?</query>
		<description>An yes/no answer to the question
		</description>
	</topic>
	<topic number="2">
		<query>How long to boil an egg?</query>
		<description>Should give an time of how long to boil an egg
		</description>
	</topic>
	<topic number="3">
		<query>How to grill the perfect steak?</query>
		<description>Gives a discription of how to grill a good steak		
                </description>
	</topic>
	<topic number="4">
		<query>How to lose fat and weight?</query>
		<description>A plan of how to lose fat and/or weight
                </description>
	</topic>
	<topic number="5">
		<query>How does a neural network work?</query>
		<description>Information about the neural network
		</description>
	</topic>

For stack exchange, the queries provided can be expected to be in the form of a question. Therefor all queries are questions. They range from a specific question (how long) to more broader questions (how does ... work?).


## Judge Results

There are two versions for the judgements. Due to practical challenges, in version 1 the queries were first implemented on a limited dataset which made use of only a few categories (the queries were in these categories). After the search engine was done, version 2 repeats the queries and judgements for the full database with all categories.

#### Version 1

| Judge 1       | Judge 2       | P@10 | P@10 |
| ------------- | ------------- | ---- | ---- |
| RRRRNNNNNN  | RRRRNNNNNN  | 0.4 | 0.4 |
| NNRRNNNNNN  | NNRRNNNNNN | 0.2 | 0.2 |
| RRRNRRNNRN  | RRRRNRRRNR  | 0.6 | 0.8 |
| RRRRNNRNRR  | RRRRRRRNRR  | 0.7 | 0.9 |
| RNRNNNNRNN  | RNRNNRNRRN  | 0.3 | 0.5 |
|average||0.44|0.56

Average precision at 10 = 0.50

From these results, we can see that the first couple of results are often relevant, which is a good sign for a Google-like search engine. There are at least 2 relevant results for each query.

We calculated Cohen's Kappa, which gives a measure for how much the judges agreed with each other (0 = minimum, 1 = maximum):<br>
Cohen's Kappa = 0.84

#### Version 2

In Version 2 the query handler has been changed so it will search in more fields of the documents. To these fields weights has been added as well.

| Judge 1       | Judge 2       | P@10 | P@10 |
| ------------- | ------------- | ---- | ---- |
| RRRRRNNNNR  | RRRRNNNNNN  | 0.6 | 0.3 |
| NNRRRNRRNN  | RRRNRRNNNN | 0.5 | 0.5 |
| RRRRRRRNRR  | RRRRNRRRNN  | 0.9 | 0.7 |
| RRRRRRRRRR  | RRRRRRNRRN  | 1.0 | 0.8 |
| RRRRNRNNNR  | RRRNNNRRRR  | 0.6 | 0.7 |
|average||0.72|0.6|


Average precision at 10 = 0.66

We calculated Cohen's Kappa, which gives a measure for how much the judges agreed with each other (0 = minimum, 1 = maximum):<br>
Cohen's Kappa = 0.62

The second version of the search engine shows much better results. This is most likely because the engine looks at a bigger portion of the document.Furhermore, there has been a change of judges as the rate of Cohen's Kappa shows; one old judge vs a new one.