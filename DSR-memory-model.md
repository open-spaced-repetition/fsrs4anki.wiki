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
var fs = [1,1];
var fd = [1,-1,-1,0.2];
var sw = [3,-0.8,-0.2,1.3,2.6,-0.2,0.6,1.5];
```

# Formula

$S_0 = fs_0\cdot(fs_1\cdot(G-1)+1)$

$D_0 = fd_0\cdot(fd_1\cdot(G-4)+1)$

$S_r = S\cdot(sw_0\cdot D^{sw_1}\cdot S^{sw_2}\cdot(e^{sw_3\cdot(1-R)}-1)+1)$

$S_f = sw_4\cdot D^{sw_5}\cdot S^{sw_6}\cdot e^{sw_7\cdot(1-R)}$

