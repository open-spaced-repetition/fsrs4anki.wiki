This document contains a list of frequently asked questions.

***

Q1: Will AnkiDroid kill this (since it still doesn't use v3 scheduling)?

A1: I don't have an Android device, so I don't know how AnkiDroid deals with the `customData` in the card field. At worst, FSRS4Anki could deal with the cards synced from AnkiDroid like the existing cards. And you can use [FSRS4Anki Helper](https://ankiweb.net/shared/info/759844606) to reschedule the existing cards. The helper will calculate the memory state for each card based on its entire review history. So it may be inconsistent with the FSRS4Anki in existing cards.

***

Q2: Would a "dormant" deck not actively being used affect the results?

A2: The cards in the "dormant" deck would have long intervals. So FSRS4Anki will predict you will forget them with a high possibility. If you remember them, FSRS4Anki will give longer intervals, but not be linear to the delay.

***

Q3: Does the algorithm change the way the card ease changes? If I just do good and hard will I be stuck in ease hell?

A3: FSRS4Anki substitutes the card ease with the difficulty variable. The lower the difficulty, the higher the factor. The ease hell is solved by mean reversion of difficulty. If you press `good` continuously, the difficulty will converge to $D_0(3)$. For more details about the algorithm, please see [Free Spaced Repetition Scheduler](https://github.com/open-spaced-repetition/fsrs4anki/wiki/Free-Spaced-Repetition-Scheduler).

***

Q4: How can I see if it's working?

A4: You can use the [AnkiWebView Inspector](https://ankiweb.net/shared/info/31746032) add-on. Open the inspector before you review the cards. Then you will get into debug mode and see the custom scheduling code in the inspector. For more details, please see: [How does the scheduler work?](https://github.com/open-spaced-repetition/fsrs4anki/wiki/How-does-the-scheduler-work%3F)

***

Q5: Does it work on existing cards, using their past review history? Or does it only work with information that is yet to be created in the future?

A5: The scheduler doesn't use the review history, but the optimizer does. The scheduler uses the ease factor and interval of cards to set memory states for existing cards. And you can use [FSRS4Anki Helper](https://ankiweb.net/shared/info/759844606) to reschedule the existing cards based on the entire review history. 

***

Q6: Once I started using this FSRS algorithm on my existing deck, if I ever have to go back to using Anki's built-in algorithm for the same deck, would that still be possible?

A6: The ease factor is modified by the v3 scheduler as usual, and FSRS4Anki doesn’t intervene in it. FSRS4Anki only modifies the interval of cards. So you can go back without any problem.

***

Q7: Once FSRS is running, which Anki settings will become irrelevant (in the sense that changing them won't affect scheduling anymore) and which won't?

A7: FSRS only modifies the long-term scheduling. So `Learning steps` and `Relearning steps` work as usual. And I recommend using the default `Learning steps` and `Relearning steps`. It is best not to set a step of more than one day.

In the latest version of FSRS4Anki, `maximum interval`,  `easy bonus`, and `hard interval` have been supported. You can modify them in  [fsrs4anki_scheduler.js](../blob/main/fsrs4anki_scheduler.js). 

The `graduating interval`, `easy interval`, `new interval`, `starting ease,` and `interval modifier` become irrelevant. The `requestRetention` of FSRS4Anki is equivalent to `interval modifier`.
