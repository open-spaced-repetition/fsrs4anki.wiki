The `interval` and `factor` of Anki's built-in scheduling, an SM-2 variation, will be automatically converted to the memory states of FSRS.

# Interval to Stability

FSRS assumes the `interval` given by Anki equal `stability` * `Interval modifier`, so `stability` = `interval` / `Interval modifier` if the card's memory states are empty.

> `Interval modifier` = `log(requestRetention)` / `log(0.9)`

# Factor to Difficulty

The stability after recall is $S^\prime_r(D,S,R) = S\cdot(e^{w_6}\cdot (11-D)\cdot S^{w_7}\cdot(e^{w_8\cdot(1-R)}-1)+1)$, so `factor` given by Anki equals $e^{sw_0}\cdot D^{sw_1}\cdot S^{sw_2}\cdot(e^{sw_3\cdot(1-R)}-1)+1$. Then `difficulty` is calculated as:

$$D = \left[\cfrac{factor - 1}{e^{sw_0}\cdot S^{sw_2}\cdot(e^{sw_3\cdot(1-R)}-1)}\right]^{\cfrac{1}{sw_1}}.$$