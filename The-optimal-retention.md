# Definition

There are two main factors important in spaced repetition:

1. How much cards I will memorize? (memorization)
2. How much time it will take? (workload)

We want to maximize the memorization and minimize the workload, and they are both related with the desired retention.

Let's say that the new card per day is constant and all reviews are done without any delay. We will have high memorization with high desired retention based on the following equation:

$memorization = \sum\limits_{i=1}^n R_i$,

where the $n$ is the number of learned cards and the $R$ is the retrievability of each learned card.

But we also have high workload because the interval is short when the desired retention is high. With short intervals, we need to reviews cards more high frequency.

As the desired retention decrease, the workload and memorization both decrease. But the tendency reverses when the desired retention is very low (usually lower than 70%) because we have to relearn a lot of forgotten cards.

So the shape of curve of workload and desired retention is U.

![image](https://github.com/open-spaced-repetition/fsrs4anki/assets/32575846/cb1aa100-e9e0-4ffb-8241-1e14b38331c9)

Then, we can calculate the workload per memorization and draw this graph:

![image](https://github.com/open-spaced-repetition/fsrs4anki/assets/32575846/9b51f0dc-667f-453d-a3fd-148525123073)

It's obvious that the optimal retention is ~85%.