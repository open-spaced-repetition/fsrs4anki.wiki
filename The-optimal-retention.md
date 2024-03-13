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

With FSRS, it's possible to simulate the learning process in Anki.

Code: https://github.com/open-spaced-repetition/fsrs-rs/blob/0634cb08b08fecb96b0b8a9caba4a5e6938e85bb/src/optimal_retention.rs#L107-L407

Here's a step-by-step overview of the simulation:

1. **Initialization and Configuration Reading**:
   - Extract various parameters from the `SimulatorConfig` configuration, such as deck size, learning span, maximum cost per day, etc.
   - Initialize the `card_table` as a zero matrix, then fill it with initial values based on the configuration (like learning span and very small values for difficulty and stability).

2. **Initialize Daily Counters and Cost Arrays**:
   - Initialize arrays for daily review counts, learning counts, memorized counts, and total daily costs.

3. **Simulation Loop**:
   - For each day (within the learning span), perform the following steps:
     - Calculate the elapsed days since last review (`delta_t`) and retrievability for learned cards, based on the card's stability and last review date.
     - Determine cards that need review and generate random values for these cards to later decide if they are forgotten.
     - Based on retrievability and random values, determine which cards are forgotten, and assign ratings to cards needing review.
     - Update the cost for cards based on whether they are forgotten, their review ratings, and cost parameters defined in the configuration.
     - Compute the cumulative sum of costs to determine the actual cards that will be reviewed (considering the daily maximum cost and review limits).
     - Determine new cards that need learning and update their costs.
     - Sample ratings for newly learned cards, update their stability and difficulty.
     - Update cards' `last_date`, `stability`, `difficulty`, `interval`, and `due` fields.
     - Update daily review counts, learning counts, memorized counts, and total costs.

4. **Return Results**:
   - Return arrays of daily memorized counts, review counts, learning counts, and daily total costs.

# Optimization

With the simulator, it's possible to predict the workload compared to memorization for each desired retention level. The optimizer uses Brent's method to find out the optimal retention.

Code: https://github.com/open-spaced-repetition/fsrs-rs/blob/0634cb08b08fecb96b0b8a9caba4a5e6938e85bb/src/optimal_retention.rs#L478-L589