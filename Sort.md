# Sorting algorithms
There are 7 types of sorts:
1. Bubble sort
2. Quick sort
3. Merge sort
4. Heap sort
5. Radix sort
6. Bucket sort
7. counting sort


## 1. Bubble sort:
Starting from 1st element and then comparing it with adjacent element. If former is greater than later then swap and by doing this we get the largest number at the end after the 1st iteration. So in order to sort n elements, we require n-1 iterations and almost n-1 comparisons.
### Logic:
1. Start comparing a[0] to a[1].
2. if a[0] > a[1], then swap i.e., a[0]=a[1] and a[1]=a[0]
3. Now compare a[1] to a[2] and repeat till we compare the last pair.
4. This is referred to as one pass and at the end of the 1st pass we get the largest number at the end point and already sorted.
5. Just repeat the comparison again and starting from a[0] but this time going till second last pair only.

## Quick sort:
It is a divide and conquer algorithm, which means the original list is divided into the multiple lists, each of them is sorted individually and then sorted output is merged to produce the sorted list.
### Logic:
1. Choose an element called pivot from the list/array. Generally pivot is the middle element of array.
2. Reorder the list so that all elements with values less than pivot are arranged before it and all the elements with values greater than that of pivot are arranged after it.Equal values can go either way. This is also known as partitioning. After partitioning, the pivot is in final position.
3. Recursively apply the above steps to sub-list of elements with smaller values and separately for elements with greater values.If the array contains only one element or zero element then the array is sorted.

## Merge Sort:


