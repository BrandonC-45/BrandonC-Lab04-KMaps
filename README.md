#Brandon Chacon
# Lab 04 - SOP/POS and KMaps

In this lab, you’ve learned how to apply KMaps, Sum Of Products and Products of
sums to simplify digital logic equations. Then, you’ve proven out that they work
using an implemented design on your Basys3 boards.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Summary

In this lab we learn how SOP and POS equations can be optimized to simplfy logic equations and shown how this is implemented through the Basys board and confirmed with a test case.

## Lab Questions

### Why are the groups of 1’s (or 0’s) that we select in the KMap able to go across edges?
Kmaps are connected in cylindrical way that the coloumns and/or rows are adjencent to the other edge as they wrap around to the other side or top to bottom.

### Why are the names Sum of Products and Products of Sums?


### Open the test.v file – how are we able to check that the signals match using XOR?
The naive.v file is the hard coded equation that give us a correct output so with a correct output we can compare this to the min/maxterms equation to make sure both outputs are the same with a XOR gate.

