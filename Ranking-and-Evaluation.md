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

Average precision at 10 = 0.50

From these results, we can see that the first couple of results are often relevant, which is a good sign for a Google-like search engine. There are at least 2 relevant results for each query.

We calculated Cohen's Kappa, which gives a measure for how much the judges agreed with each other (0 = minimum, 1 = maximum):<br>
Cohen's Kappa = 0.84

#### Version 2

| ------------- | ------------- | ---- | ---- |
| Judge 1       | Judge 2       | P@10 | P@10 |
| ------------- | ------------- | ---- | ---- |
| RRRRRNNNNR  | RRRRNNNNNN  | 0.6 | 0.3 |
| NNRRRNRRNN  | RRRNRRNNNN | 0.5 | 0.5 |
| RRRNRRNNRN  | RRRRNRRRNN  | 0.6 | 0.7 |
| RRRRNNRNRR  | RRRRRRNRRN  | 0.7 | 0.8 |
| RNRNNNNRNN  | RRRNNNRRRR  | 0.3 | 0.7 |


Average precision at 10 = 0.50

We calculated Cohen's Kappa, which gives a measure for how much the judges agreed with each other (0 = minimum, 1 = maximum):<br>
Cohen's Kappa = 0.84

## The answers to the query

1. http://buddhism.stackexchange.com/questions/16127/Is-it-sinful-to-masturbate-in-Bhutanese-variety-of-Vajrayana?
2. http://christianity.stackexchange.com/questions/48/What-is-the-biblical-basis-to-claim-that-masturbation-is-a-sin?
3. http://judaism.stackexchange.com/questions/18398/What-is-the-philosophy-or-logic-for-considering-masturbation-to-be-sinful?
4. http://christianity.stackexchange.com/questions/35491/Did-Thomas-Aquinas-rate-masturbation-as-a-greater-sin-than-rape?
5. http://buddhism.stackexchange.com/questions/18311/Therapeutic-Effects-of-Masturbation
6. http://english.stackexchange.com/questions/181280/Is-there-a-passive-form-of-%E2%80%9Cto-masturbate%E2%80%9D?
7. http://skeptics.stackexchange.com/questions/2904/Is-masturbation-bad-for-one's-health?
8. http://judaism.stackexchange.com/questions/78111/Masturbating-to-stop-prostate-cancer
9. http://health.stackexchange.com/questions/11856/Is-it-safe-to-cease-masturbation-for-good?
10. http://judaism.stackexchange.com/questions/80327/Is-it-prohibited-for-Noahides-to-masturbate?

#### Query 2: How long to boil an egg?

1. http://cooking.stackexchange.com/questions/36908/How-long-can-boiled-eggs-be-stored-in-the-fridge?
2. http://cooking.stackexchange.com/questions/37298/How-long-to-steam-eggs-for?-(Instead-of-hard-boiling)
3. http://cooking.stackexchange.com/questions/1162/How-to-soft-boil-an-egg
4. http://cooking.stackexchange.com/questions/22536/Reheating-boiled-eggs-for-scotch-eggs
5. http://cooking.stackexchange.com/questions/4574/How-to-measure-egg-boiling-time?
6. http://cooking.stackexchange.com/questions/37169/Can-soft-boiled-eggs-be-reboiled-and-turned-into-hard-boiled-eggs?
7. http://cooking.stackexchange.com/questions/5198/Boil-an-egg-in-the-microwave
8. http://cooking.stackexchange.com/questions/24295/Soft-Boiled-Egg-Science
9. http://physics.stackexchange.com/questions/242688/Entropy-change-in-a-boiling-egg
10. http://judaism.stackexchange.com/questions/71433/Hard-Boiled-Eggs

#### Query 3: How to grill the perfect steak?

1. http://cooking.stackexchange.com/questions/82601/Grilling-beef-steak-on-a-contact-grill
2. http://cooking.stackexchange.com/questions/16257/Cooking-steak-on-the-grill
3. http://cooking.stackexchange.com/questions/15861/How-to-make-entrec%C3%B4te-steaks-on-a-grill?
4. http://cooking.stackexchange.com/questions/47140/Is-it-better-to-fry-or-grill-a-steak?
5. http://cooking.stackexchange.com/questions/56169/Is-it-possible-to-join-two-thin-steaks-together-on-the-grill?
6. http://cooking.stackexchange.com/questions/46932/What-are-the-effects-of-salting-a-thin-steak-that's-grilled-on-a-pan?
7. http://cooking.stackexchange.com/questions/47511/How-can-I-evenly-grill-a-thin-steak-on-a-skillet?
8. http://cooking.stackexchange.com/questions/14705/How-do-you-grill-a-perfect-burger?
9. http://cooking.stackexchange.com/questions/42451/How-to-determine-perfect-pan-temperature-for-steak?
10. http://cooking.stackexchange.com/questions/3218/How-do-you-cook-a-steak-like-those-found-in-fine-steakhouses?

#### Query 4: How to lose fat and weight?

1. http://fitness.stackexchange.com/questions/24053/Losing-stomach-fat-without-losing-weight
2. http://fitness.stackexchange.com/questions/29479/how-to-lose-fat-hips-after-weight-loss?
3. http://fitness.stackexchange.com/questions/19401/How-do-I-lose-body-fat-without-losing-body-weight?
4. http://fitness.stackexchange.com/questions/7439/Can-I-lose-fat-but-stay-the-same-weight?
5. http://fitness.stackexchange.com/questions/20946/how-to-lose-bum-fat
6. http://fitness.stackexchange.com/questions/6663/How-to-lose-waist-fat?
7. http://fitness.stackexchange.com/questions/15775/Information-overload-makes-me-unsure-of-how-to-lose-fat-weight
8. http://fitness.stackexchange.com/questions/18878/How-to-lose-fat-while-lifting-weights-and-not-doing-any-cardio?
9. http://fitness.stackexchange.com/questions/13255/How-to-lose-fat-fast-and-healthily?
10. http://fitness.stackexchange.com/questions/10324/How-to-get-rid-of-belly-fat-(six-pack)-without-losing-weight?

#### Query 5: How does a neural network work?

1. http://cs.stackexchange.com/questions/56805/How-does-a-recurrent-connection-in-a-neural-network-work?
2. http://mathematica.stackexchange.com/questions/141027/How-does-progress-monitor-of-Neural-Network-in-Mathematica-11.1.0-work
3. http://scicomp.stackexchange.com/questions/6921/How-to-setup-a-Neural-Network?
4. http://cogsci.stackexchange.com/questions/1881/Does-this-neural-network-model-exist?
5. http://ai.stackexchange.com/questions/2398/Is-Cellular-Neural-Network-(CNN)-Neural-Network?
6. http://biology.stackexchange.com/questions/42106/How-does-the-brain-train-its-neural-network?
7. http://mathematica.stackexchange.com/questions/141273/How-to-change-weights-of-a-neural-network
8. http://mathematica.stackexchange.com/questions/151591/How-to-delete-the-parameter-of-a-Neural-Network?
9. http://cs.stackexchange.com/questions/61238/Why-updating-only-a-part-of-all-neural-network-weights-does-not-work?
10. http://security.stackexchange.com/questions/19468/Neural-networks-&-anomaly-detection