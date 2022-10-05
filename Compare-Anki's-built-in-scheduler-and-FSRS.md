For simplicity, the comparison only focuses on the intervals given in different rating sequences. The ratings in (re)learning steps will be ignored, only consider the first rating of new cards.

The default parameters of FSRS for comparison: 
```javascript
var w = [1, 1, 5, -1, -1, 0.1, 1.5, -0.2, 0.8, 2, -0.2, 0.2, 1];
```

# Case one: press `good` continuously, with different first ratings.

Rating sequence: `1,3,3,3,3,3,3,3,3,3`

Anki's intervals: `1,3,8,20,50,125,313,783,1958,4895`

FSRS's intervals: `1,3,7,15,30,57,104,181,304,493`

***

Rating sequence: `2,3,3,3,3,3,3,3,3,3`

Anki's intervals: `1,3,8,20,50,125,313,783,1958,4895`

FSRS's intervals: `2,5,12,27,55,104,188,324,536,856`

*** 

Rating sequence: `3,3,3,3,3,3,3,3,3,3`

Anki's intervals: `1,3,8,20,50,125,313,783,1958,4895`

FSRS's intervals: `3,8,20,45,92,175,315,538,881,1389`

***

Rating sequence: `4,3,3,3,3,3,3,3,3,3`

Anki's intervals: `4,10,25,63,158,395,988,2470,6175,15438`

FSRS's intervals: `4,12,30,68,141,270,485,825,1342,2100`
