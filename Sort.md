### Quick
**Definition**

# choose pivot
swap a[1,rand(1,n)]

# 2-way partition
k = 1
for i = 2:n, if a[i] < a[1], swap a[++k,i]
swap a[1,k]
→ invariant: a[1..k-1] < a[k] <= a[k+1..n]

# recursive sorts
sort a[1..k-1]
sort a[k+1,n]

**Key Concepts**
* 

**Examples**

**Techniques**

**Resources**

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