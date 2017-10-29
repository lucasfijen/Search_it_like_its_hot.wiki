Our 5 queries for which we tested our search engine of Stack Overflow:

	<topic number="1"  >
		<query>Is masturbation a sin?</query>
		<description>An yes/no answer to the question
		</description>
	</topic>
	<topic number="2">
		<queryHow long to boil an egg?</query>
		<description>Should give an time of how long to boil an egg
		</description>
	</topic>
	<topic number="3"  >
		<query>How to grill the perfect steak</query>
		<description>Gives a discription of how to grill a good steak		</description>
	</topic>
	<topic number="4"  >
		<query>How to lose fat and weight?</query>
		<description>A plan of how to lose fat and/or weight
	</topic>
	<topic number="5"  >
		<query>How does a neural network work?</query>
		<description>Information about the neural network
		</description>
	</topic>

### Judge Results


| Judge 1       | Judge 2       | P@10 | P@10 |
| ------------- | ------------- | ---- | ---- |
| RRRRNNNNNN  | RRRRNNNNNN  | 0.4 | 0.4 |
| NNRRNNNNNN  | NNRRNNNNN | 0.2 | 0.2 |
| RRRNRRNNRN  | RRRRNRRRNR  | 0.6 | 0.8 |
| RRRRNNRNRR  | RRRRRRRNRR  | 0.7 | 0.9 |
| RNRNNNNRNN  | RNRNNRNRR  | 0.3 | 0.5 |

Average precision at 10 = 0.50

We calculated Cohen's Kappa, which gives a measure for how much the judges agreed with each other (0 = minimum, 1 = maximum):<br>
Cohen's Kappa = 0.84

