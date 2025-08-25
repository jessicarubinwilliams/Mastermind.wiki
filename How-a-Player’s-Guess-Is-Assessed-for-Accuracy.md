# How a Player’s Guess Is Assessed for Accuracy

## Feedback data provided to the player
* CorrectPositions: the count of numbers that are exactly right and in the right place.
* CorrectNumbers: the count of numbers that are right somewhere Secret Combination regardless of place.

Which specific numbers were right is not revealed. Only the counts are returned.

## High level overview of assessment logic

* Compare each place for exact matches.
* Count how many times each number appears in the secret combination and in the guess.
* For each number in either the secret combination or the guess only count what is in common.

## Step by step

### 1. Compare same positions

Look at each index. If the number in the guess is the same as the number in the secret combination at that index add one to CorrectPositions.

### 2. Count how many times each number appears

Ignore positions. Make a simple count of how many zeros present, how many ones present, and so on.  
Do this once for the secret combination and once for the guess.

#### Why count this way

* It keeps track of duplicates. If the secret combination has two ones, the count for number one is two.
* It ignores position on purpose. Position is handled in Step 1.

### 3. Add the shared quantity for each number

For each number look at the two counts from Step 2 and add only the quantity that appears in both.  
Said another way, for each number only count what the secret combination and the guess have in common.
The sum of these shared amounts across all numbers is CorrectNumbers.

## Examples

**Example A no duplicates**     
Secret 0 1 3 5     
Guess 0 1 5 6     

CorrectPositions  
Index 0 matches and index 1 matches so CorrectPositions is 2

Number counts  
Secret counts 0 to 1  1 to 1  3 to 1  5 to 1  
Guess counts  0 to 1  1 to 1  5 to 1  6 to 1

Shared amount per number  
Zero shares 1  one shares 1  three shares 0  five shares 1  six shares 0  
CorrectNumbers is 3

**Example B with duplicates**     
Secret 1 1 2 3     
Guess 1 2 2 4     

CorrectPositions  
Index 0 matches and index 2 matches so CorrectPositions is 2     

Number counts  
Secret counts 1 to 2  2 to 1  3 to 1  
Guess counts  1 to 1  2 to 2  4 to 1

Shared amount per number  
One shares 1  two shares 1  three shares 0  four shares 0  
CorrectNumbers is 2     

**Example C why unique sets are not enough**     

If you only looked at unique numbers you would miss duplicates     
Secret 1 1 0 0     
Guess 1 0 1 1     

Unique sets in common are 0 and 1 which looks like 2 but that is wrong  
Counts show secret 1 to 2 and 0 to 2  guess 1 to 3 and 0 to 1  
Shared amount is ones share 2 and zeros share 1  
CorrectNumbers is 3     

## Why this approach

* It reads like a checklist. Compare positions then count numbers then add the shared amounts.
* It works with duplicates. Counting per number and adding the shared amount handles repeats naturally.
* It is efficient and simple. One pass for position matches and simple counts for the rest.
* It separates concerns. Position accuracy and number presence are computed separately so each idea stays simple.


