# README

## Program Title

Finding Minimum and Maximum Elements Using Divide and Conquer

## Objective

To find the minimum and maximum elements in an array using the Divide and Conquer technique and compare its number of comparisons with the Naive approach.

## Algorithm

1. Divide the array into two halves.
2. Recursively find the minimum and maximum in each half.
3. Compare the minimum values of both halves to get the overall minimum.
4. Compare the maximum values of both halves to get the overall maximum.
5. Count the number of comparisons performed.
6. Compare the results with the Naive method.

## Input

* A list of integers.

Example:

```
[3, 1, 7, 4, 9, 2, 8, 5, 6, 0]
```

## Output

* Minimum element
* Maximum element
* Number of comparisons using Divide and Conquer
* Number of comparisons using Naive approach
* Performance analysis for different input sizes

## Time Complexity

* Divide and Conquer: **O(n)**
* Naive Method: **O(n)**

## Space Complexity

* Divide and Conquer: **O(log n)** (recursion stack)
* Naive Method: **O(1)**

## Language Used

Python 3

## Conclusion

The Divide and Conquer method successfully finds the minimum and maximum elements while using fewer comparisons than the Naive method, making it more efficient for large datasets.
