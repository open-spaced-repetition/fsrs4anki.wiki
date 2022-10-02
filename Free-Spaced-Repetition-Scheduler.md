# Symbol

- $R$: Retrievability (probability of recall)
- $S$: Stability (interval when R=90%)
  - $S'_r$: new stability after recall
  - $S'_f$: new stability after forgetting
- $D$: Difficulty ( $D \in [1, 10]$ )
- $G$: Grade (rating at Anki):
  - $1$: `again`
  - $2$: `hard`
  - $3$: `good`
  - $4$: `easy`

# Default Parameters

```javascript
var f_s = [1,1];
var f_d = [1,-1,-1,0.2];
var s_w = [3,-0.8,-0.2,1.3,2.2,-0.3,0.3,1.2];
```

# Formula

> The $fs_i$, $fd_i$ and $sw_i$ denote f_s[i], f_d[i] and s_w[i].

The initial stability after the first rating: 

$$S_0(G) = fs_0 + (G-1) \cdot fs_1,$$

where the $S_0(1)=fs_0$ is the initial stability when the first rating is `again`. When the first rating is `easy`, the initial stability is $S_0(4)=fs_0 + 3\cdot fs_1$.

***

The initial difficulty after the first rating: 

$$D_0(G) = fd_0 + (G-4) \cdot fd_1,$$

where the $D_0(4)=df_0$ when the first rating is `easy`.

***

The retrievability of $t$ days since the last review:

$$R(t,S) = 0.9^{\frac{t}{S}},$$

where $R(t,S)=0.9$ when $t=S$.

***

The new stability after recall:

$$S'_r(D,S,R) = S\cdot(e^{sw_0}\cdot D^{sw_1}\cdot S^{sw_2}\cdot(e^{sw_3\cdot(1-R)}-1)+1).$$

Let $SInc$ denotes $\cfrac{S'_r(D,S,R)}{S}$, i.e., Anki's `factor`, here are some laws:

1. The larger the $D$, the less the $SInc$.
2. The larger the $S$, the less the $SInc$, which means the marginal effect on memory consolidation.
3. The less the $R$, the larger the $SInc$, which means the desirable difficulty.
4. The $SInc$ is always bigger than 1.

The following 3D visualization could help understand.

![image](https://user-images.githubusercontent.com/32575846/192936891-1a3c4fd8-974b-4b87-ad76-8ba774500361.png)

***

The stability after forgetting (i.e., post-lapse stability):

$$S'_f(D,S,R) = sw_4\cdot D^{sw_5}\cdot S^{sw_6}\cdot e^{sw_7\cdot(1-R)}.$$

For example, if $D=2$ and $R=0.9$, with default parameters, $S'_f(S=100) = 2.2\cdot 2^{-0.3} \cdot 100^{0.3} \cdot e^{1.2(1-0.9)} \approx 8$ and $S'_f(S=1) \approx 2$.

You can play the function in [post-lapse stability - GeoGebra](https://www.geogebra.org/calculator/dzwn2zwh).

![image](https://user-images.githubusercontent.com/32575846/192935271-3b868490-b893-41bd-873c-2a0cf9d96bb1.png)


***

The new difficulty after review:

$$D'(D,G) = fd_3 \cdot D_0(3) +(1 - fd_3) \cdot (D + fd_2 \cdot (G - 3)).$$

It will calculate the new difficulty with $D' = D + fd_2 \cdot (G - 3)$, and then apply the mean reversion $fd_3 \cdot D_0(3) + (1 - fd_3) \cdot D'$ to avoid "ease hell".