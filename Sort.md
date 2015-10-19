### Quick Sort

Quick Sort selects an element as a pivot and partitions the smaller elements to the left of the pivot and the larger elements to the right of the pivot.

1. Select a pivot (e.g. first, last, random or median element)
2. Partition the array (e.g. move values smaller than the selected pivot to the left and values larger than the pivot to the right)
3. Continue repeating steps 1 and 2 for each half of the array.
4. End condition -  The array is sorted when the start index of the sub-array to be sorted is greater than or equal to the end index.

``

     function quickSort(numArray, start, end, pivotType) {
         if (start < end) {
             var pivotIdx = getPivotIdx(start, end, pivotType);
             pivotIdx = partition(numArray, start, end, end); 
             quickSort(numArray, start, pivotIdx - 1, pivotType);
             quickSort(numArray, pivotIdx + 1, end, pivotType);
          } 
     }

     function swap(numArray, index1, index2) {
         var val = numArray[index1];
         numArray[index1] = numArray[index2];
         numArray[index2] = val;
     };

     function getPivotIdx(start, end, pivotType) {
       var pivotIdx = end;
       switch (pivotType) {
          case "end": pivotIdx = end;
            break;
          case "start": pivotIdx = start;
            break;
          case "middle": pivotIdx = Math.round((end - start)/2);
            break;  
        }
        return pivotIdx;
     }

     function partition(numArray, start, end, pivotIdx) {
        var x = numArray[pivotIdx]; // pivot
        var i = (start - 1); // Index of smaller element
        var last = end - 1;

        for (var j = start; j <= last; j++) {
            // If current element is smaller than or equal to pivot 
            if (numArray[j] <= x) {
                i++; // increment index of smaller element
                swap(numArray, i, j); // Swap current element with index
            }
        }
        i++;
        swap(numArray, i, end);
       return (i);
     }

     
 
**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**
[GeeksForGeeks](http://geeksquiz.com/quick-sort/)
***
### Bubble
**Definition**
A Bubble Sort does multiple passes traversing the array and swapping items that are not in order.  

for i = 1:n,
    swapped = false
    for j = n:i+1, 
        if a[j] < a[j-1], 
            swap a[j,j-1]
            swapped = true
    → invariant: a[1..i] in final position
    break if not swapped
end
**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**

***
### Merge
A Merge sort divides the array into halves and then continues to divide each sub array into halves until it can't be divided any further.  Then it sorts the halves and merges them back together.

# split in half
m = n / 2

# recursive sorts
sort a[1..m]
sort a[m+1..n]

# merge sorted sub-arrays using temp array

**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**
[GeeksforGeeks](http://geeksquiz.com/merge-sort/)

***
### Selection
Selection sort traverses the array with a sliding window and finds the smallest element in the window and swaps it with the first element of the window.

**Definition**


**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**

***
### Insertion
**Definition**
Starting with the second element in the array, position it in order in the previous elements. 

**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**
[GeeksforGeeks](http://geeksquiz.com/insertion-sort/)
***
### Radix
**Definition**


**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**
[GeeksforGeeks](http://www.geeksforgeeks.org/radix-sort/)
[Wikipedia](https://en.wikipedia.org/wiki/Radix_sort)
***
### Heap
**Definition**

# heapify
for i = n/2:1, sink(a,i,n)
→ invariant: a[1,n] in heap order

# sortdown
for i = 1:n,
    swap a[1,n-i+1]
    sink(a,1,n-i)
    → invariant: a[n-i+1,n] in final position
end

# sink from i in a[1..n]
function sink(a,i,n):
    # {lc,rc,mc} = {left,right,max} child index
    lc = 2*i
    if lc > n, return # no children
    rc = lc + 1
    mc = (rc > n) ? lc : (a[lc] > a[rc]) ? lc : rc
    if a[i] >= a[mc], return # heap ordered
    swap a[i,mc]
    sink(a,mc,n)

**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**
[GeeksforGeeks](http://geeksquiz.com/heap-sort/)
***