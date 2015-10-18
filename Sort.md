### Quick Sort

Quick Sort selects an element as a pivot and partitions the smaller elements to the left of the pivot and the larger elements to the right of the pivot.

1. Select a pivot (e.g. first, last, random or median element)
2. Partition the array (e.g. move values smaller than the selected pivot to the left and values larger than the pivot to the right)
3. Continue repeating steps 1 and 2 for each half of the array.
4. End condition -  The array is sorted when the start index of the sub-array to be sorted is greater than or equal to the end index.

``
     // Swap values
     function swap(numArray, index1, index2) {
         "use strict";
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
        "use strict";
        var x = numArray[pivotIdx]; // pivot
        var i = (start - 1); // Index of smaller element
        var last = end - 1;

        for (var j = start; j <= last; j++) {
        // If current element is smaller than or equal to pivot 
        if (numArray[j] <= x) {
            i++; // increment index of smaller element
           var action = "partition - swap";
           outputStep(stepNum, numArray, i, j, action);
           stepNum++;
           swap(numArray, i, j); // Swap current element with index
        }
      }
      i++;
      var action = "end partition - swap";
      outputStep(stepNum, numArray, i, j, action);
      stepNum++;
      swap(numArray, i, end);
      return (i);
     }

     /* arr[] --> Array to be sorted, l  --> Starting index, h  --> Ending index */
     var stepNum = 1;

     function quickSort(numArray, start, end, pivotType) {
        "use strict";
       if (start < end) {
          var pivotIdx = getPivotIdx(start, end, pivotType);
          var action = "array[" + pivotIdx + "] = " + numArray[pivotIdx];
          outputStep(stepNum, numArray, start, end, action);
          stepNum++;
          pivotIdx = partition(numArray, start, end, end); /* Partitioning index */
          quickSort(numArray, start, pivotIdx - 1, pivotType);
          quickSort(numArray, pivotIdx + 1, end, pivotType);
       } else {
           var action = "Done";
           outputStep(stepNum, numArray, start, end, action);
           stepNum++;
        }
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
Walk the array and swap items that are not in order.  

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
**Definition**

# split in half
m = n / 2

# recursive sorts
sort a[1..m]
sort a[m+1..n]

# merge sorted sub-arrays using temp array
b = copy of a[1..m]
i = 1, j = m+1, k = 1
while i <= m and j <= n,
    a[k++] = (a[j] < b[i]) ? a[j++] : b[i++]
    → invariant: a[1..k] in final position
while i <= m,
    a[k++] = b[i++]
    → invariant: a[1..k] in final position
**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**

***
### Selection
**Definition**
for i = 1:n,
    k = i
    for j = i+1:n, if a[j] < a[k], k = j
    → invariant: a[k] smallest of a[i..n]
    swap a[i,k]
    → invariant: a[1..i] in final position
end

**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**

***
### Insertion
**Definition**

for i = 2:n,
    for (k = i; k > 1 and a[k] < a[k-1]; k--) 
        swap a[k,k-1]
    → invariant: a[1..i] is sorted
end
**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**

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

***