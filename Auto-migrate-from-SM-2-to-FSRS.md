The `interval` and `factor` of Anki's built-in scheduling, an SM-2 variation, will be automatically converted to the memory states of FSRS.

# Interval to Stability

FSRS assumes the `interval` given by Anki equal `stability` * `Interval modifier`, so `stability` = `interval` / `Interval modifier` if the card's memory states are empty.

> `Interval modifier` = `log(requestRetention)` / `log(0.9)`

# Ease Factor to Difficulty

The stability after recall is $S^\prime_r(D,S,R) = S\cdot(e^{w_6}\cdot (11-D)\cdot S^{w_7}\cdot(e^{w_8\cdot(1-R)}-1)+1)$, so `ease factor` given by Anki equals $e^{w_6}\cdot (11-D)\cdot S^{w_7}\cdot(e^{w_8\cdot(1-R)}-1)+1$. Then `difficulty` is calculated as:

$$D = 11 - \cfrac{factor - 1}{e^{w_6}\cdot S^{w_7}\cdot(e^{w_8\cdot(1-R)}-1)}.$$