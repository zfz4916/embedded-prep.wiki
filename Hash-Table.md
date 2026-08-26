If there have a linked list, how should we get a data? Maybe you will say: Traverse. But, while the linked list has a billion data, shell we still use this method? It's such a waste of time.

Array can serch a data by subscript directly, so we can use array to do it. How should we organize the data rationally so that lookups can be highly efficient? There are several methods:

### 1. Division remainder method

We can use the modulo method for hashing. There have a array `s[]`, and five elements: { 2, 16, 22, 23, 10000000001}. Of course, the size of this array is 5 at least. But how to find a most eddicient size to store elements? Try 10 firstly, we use `s[10]`.

Next, take modulo 10 of all elements: 2 % 10 = 2, s[2] = 2; 16 % 10 = 6, s[6] = 16. But...

22 % 10 = 2, s[2] has have data, where shoule we put 22? The answer is `s[3]`. If s[3] has have element, then try s[4]... This is called a hash collision. Move the conflicting elements back until no collision occurs. Is method is called "linear probing"（线性探查）. Next, 10000000001 % 10 = 1, s[1] = 10000000001.

The above covers data storage. What about lookup?

For linear probing:

1. Compute the hash index of the target key. (there use modulo.)

2. Check the position at this index.

3. If the key matches, we find it.

4. If not, probe the next position backward until we find the key or an empty slot.

But there have an another quention: what should we do, if hash collision alaways occured. In other words, the data volume exceeds the available space. Now we should invoke a new word: "loat factor". The load factor refers to the ratio of the number of stored entries to the total capacity of the hash table. 

Given 10 slots（槽位） in total and 5 stored entries, the load factor equals 0.5. When the load factor hits 0.7, we need to resize（扩容） the hash table. After the hash table is resized, all stored entries must be rehashed and relocated. The capacity will be increased, and we take modulo with the new capacity instead.

### 2. Hash Bucket

Hash buckets correspond to separate chaining. The hash table consists of an array of buckets. Multiple entries with the same hash index are all placed into this bucket, which usually contains a linked list or a red-black tree.

There have a contract, the elements are {2, 22, 222, 2222, 22222, ...}. If we modulo 10, the response are always 2. Hence, we can see that data sharing the same remainder cannot be handled this way.

Therefore, we use hash buckets. A hash bucket stores conflicting values at the same index and manages them with a singly linked list. The structure of hash buckets greatly addresses the drawback that linear probing cannot handle hash collisions. Meanwhile, the time complexity for accessing elements in a singly linked list is on the order of O(n). When the number of elements in the linked list becomes excessively large, the list will be converted into a red-black tree to improve query efficiency (O (log n)).

Hash buckets also have the issue of load factor, which follows the same logic as that of linear probing.
Similarly, resizing is triggered when the value exceeds 0.7.
Resizing refers to expanding the array.
After resizing, the length of each singly linked list will also decrease.

### 3. Open Addressing (Linear Probing / Quadratic Probing)

Open Addressing (Linear Probing / Quadratic Probing)
Quadratic Probing: Lookup becomes slow when data clusters together.
To speed up lookups, the offset for the next probing position is not 1; instead, it follows a quadratic offset.
