# Symbol

- $R$: Retrievability (probability of recall)
- $S$: Stability (interval when R=90%)
  - $S_r$: Stability after recall
  - $S_f$: Stability after forgetting
- $D$: Difficulty
- $G$: Grade (rating at Anki):
  - $1$: again
  - $2$: hard
  - $3$: good
  - $4$: easy

# Parameters

```javascript
var f_s = [1,1];
var f_d = [1,-1,-1,0.2];
var s_w = [3,-0.8,-0.2,1.3,2.6,-0.2,0.6,1.5];
```

# Formula

$S_0 = f\\_s[0]\cdot(f\\_s[1]\cdot(G-1)+1)$

$D_0 = f\\_d[0]\cdot(f\\_d[1]\cdot(G-4)+1)$

$S_r = S\cdot(s\\_w[0]\cdot D^{s\\_w[1]}\cdot S^{s\\_w[2]}\cdot(e^{s\\_w[3]\cdot(1-R)}-1)+1)$

$S_f = s\\_w[4]\cdot D^{s\\_w[5]}\cdot S^{\\_w[6]}\cdot(e^{s\\_w[7]\cdot(1-R)}-1)$

