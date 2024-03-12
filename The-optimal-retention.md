# Definition

When we talk about spaced repetition, two things really matter:

1. How many flashcards will I remember? (memorization)
2. How long will it take? (workload)

We want to remember as much as possible without it taking too much time. Both goals depend on the desired retention in FSRS.

Imagine we’re adding new cards constantly every day and doing reviews on time. Our memorization will be high if we set a high desired retention.

$memorization = \sum\limits_{i=1}^n R_i$,

where $n$ is how many cards we’ve learned, and $R_i$ is the probability we can recall each card.

But high desired retention means we have to review cards more often, which increases our workload. When we lower our desired retention, both our workload and how much we remember go down. However, if the desired retention is really low (like under 70%), we forget a lot and have to relearn cards, making our workload go up again.

As the desired retention decrease, the workload and memorization both decrease. But the tendency reverses when the desired retention is very low (usually lower than 70%) because we have to relearn a lot of forgotten cards.

This makes a U-shape when we plot how long we have to review against what desired retention we set.

![image](https://github.com/open-spaced-repetition/fsrs4anki/assets/32575846/cb1aa100-e9e0-4ffb-8241-1e14b38331c9)

Next, if we look at workload compared to memorization, we can draw another graph. This shows us that the optimal retention is around 85%.

![image](https://github.com/open-spaced-repetition/fsrs4anki/assets/32575846/9b51f0dc-667f-453d-a3fd-148525123073)

# Simulation

> work in progress