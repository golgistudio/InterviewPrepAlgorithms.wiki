### Quick Sort

Quick Sort selects an element as a pivot and partitions the smaller elements to the left of the pivot and the larger elements to the right of the pivot.

1) Select a pivot (e.g. first, last, random or median element)
2) Partition the array (e.g. move values smaller than the selected pivot to the left and values larger than the pivot to the right)
3) Repeat steps 1 and 2 for each half of the array

**Definition**

    /* This function takes last element as pivot, places the pivot element at its
    correct position in sorted array, and places all smaller (smaller than pivot)
    to left of pivot and all greater elements to right of pivot */
    int partition (int arr[], int l, int h)
    {
       int x = arr[h];    // pivot
       int i = (l - 1);  // Index of smaller element
 
       for (int j = l; j <= h- 1; j++)
       {
           // If current element is smaller than or equal to pivot 
           if (arr[j] <= x)
           {
                i++;    // increment index of smaller element
                swap(&arr[i], &arr[j]);  // Swap current element with index
           }
       }
       swap(&arr[i + 1], &arr[h]);  
       return (i + 1);
    }
 
    /* arr[] --> Array to be sorted, l  --> Starting index, h  --> Ending index */
    void quickSort(int arr[], int l, int h)
    {
        if (l < h)
        {
            int p = partition(arr, l, h); /* Partitioning index */
            quickSort(arr, l, p - 1);
            quickSort(arr, p + 1, h);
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