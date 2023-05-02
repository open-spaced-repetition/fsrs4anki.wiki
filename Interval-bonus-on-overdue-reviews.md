In FSRS, the "delay" will affect the next interval via these formulas: 

$$R(t,S) = 0.9^{\frac{t}{S}},$$

$$S^\prime_r(D,S,R) = S\cdot(e^{w_6}\cdot (11-D)\cdot S^{w_7}\cdot(e^{w_8\cdot(1-R)}-1)+1).$$

With the increment of the "delay", retention decays. Then the new stability after the recall will increase. Instead of linear increasing like the sm-2/Anki algorithm, it will converge to an upper limit, which depends on your parameters of FSRS:

![image](https://user-images.githubusercontent.com/32575846/235642239-25de48b8-5dc6-4450-94e5-0bbf8165a559.png)

You can modify them in this playground: https://www.geogebra.org/calculator/ahqmqjvx.