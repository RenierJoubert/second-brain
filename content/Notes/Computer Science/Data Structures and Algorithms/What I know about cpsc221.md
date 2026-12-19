
# Linked Lists

These are data structures built with structs with some data and a pointer to the next node (and to the previous node if doubly linked). They can have a head pointer and a tail pointer. Insertion complexity depends on where, but in the worst case if we want to insert at the end of the list we need access to the node before where we want to do the insertion, so with no tail pointer this is O(n). Insertion at the head is O(1) though. These are nice because we dont need to resize them like with arrays, but they have poor cache performance as they are allocated randomly across the heap and contiguously.

> [!Danger] Not contiguous, and removal
> - Wrong: the nodes are *not* contiguous, they are scattered across the heap. That is exactly why the cache performance is poor.
> - Missing: removal. We need the node before the one we are deleting, so removing from the back of a singly linked list is $O(n)$ even with a tail pointer. Doubly linked with a tail pointer makes this $O(1)$.
> - Missing: there is no indexing, so getting to the $i$th element is $O(n)$ and we cannot do an efficient binary search.
> - Missing: `delete` the node you unlink, and never traverse using the head pointer itself, otherwise you leak memory.

> [!Tip] Where the linked list running times come from
> There are only two costs. Changing pointers is $O(1)$, as it is the same few assignments no matter how long the list is. *Walking* is $O(n)$, as the only way to reach a node is to follow `next` from the front. So for each operation, ask if we need to walk.
>
> | Operation | Head only | Head + tail | Doubly, head + tail |
> | --- | --- | --- | --- |
> | Insert at front | $O(1)$ | $O(1)$ | $O(1)$ |
> | Insert at back | $O(n)$ | $O(1)$ | $O(1)$ |
> | Remove from front | $O(1)$ | $O(1)$ | $O(1)$ |
> | Remove from back | $O(n)$ | $O(n)$ | $O(1)$ |
> | Find, or insert / remove in the middle | $O(n)$ | $O(n)$ | $O(n)$ |
>
> The one to watch is removing from the back. A tail pointer gives us the last node, but we need the one *before* it, and without `prev` pointers we have to walk there from the head.
>
> Arrays are the opposite. Getting to index $i$ is $O(1)$, but inserting at the front is $O(n)$ as every element needs to shift over.


# Stacks

Stacks are a last-in first-out data structure (LIFO). We can implement a stack with O(1) pop and push by using a linked list with a head pointer and putting the top of the stack at the front of the list (where the head points).

> [!Danger] Missing the array version
> - What you wrote is right.
> - Missing: with an array the top is the last occupied index. Pop is $O(1)$, push is $O(1)$ amortized if we double when full, but $O(n)$ in the worst case. We would pick it for the cache performance.

# Queues 

Queues are a fair data structure, they are first-in first-out (FIFO). We can implement a queue using a linked list with a head and tail pointer, except we enqueue at the back and dequeue at the front, this doesnt matter with a doubly linked list though, we just need to have access to the node before to remove and the node after to insert.

> [!Danger] Insertion needs the node before
> - Wrong: inserting also needs the node *before* the spot, not the node after. This is why a singly linked queue enqueues at the tail and dequeues at the head, as dequeuing at the tail would be $O(n)$.
> - Missing: the circular array. Enqueue goes at `(front + num) % capacity`, and after a dequeue `front = (front + 1) % capacity`, so both are $O(1)$ until it is full. When resizing, the wrapped elements need to be unwrapped.

> [!Tip] Where the queue running times come from
> With a linked list, enqueue changes `back->next` and `back`, and dequeue moves `front` to the next node. We have pointers to both ends so we never walk, hence both are $O(1)$.
>
> With an array, if we always kept the front at index 0 then each dequeue would shift everything down by one, which is $O(n)$. The circular array moves the `front` index instead of the elements, so it is one calculation and $O(1)$.
>
> When the array is full, the resize copies all $n$ elements, so that one enqueue is $O(n)$. If we double each time then enqueue is $O(1)$ amortized, for the same reason as in the array resizing section.

# Selection Sort
In selection sort, we iterate over an array and find the minimal element, then bring it to the front of the array, then continue starting at the next index and bringing that minimal element to that index and so on. This is O(n^2).

> [!Danger] Missing the counts and the invariant
> - Missing: it is $\Theta(n^2)$ in *every* case, even if already sorted, as it always makes $\frac{n(n-1)}{2}$ comparisons.
> - Missing: it only makes $n-1$ swaps, so it is useful when writes are expensive. Memory is $O(1)$.
> - Missing: the loop invariant. Before iteration `i`, `arr[0..i-1]` contains the `i` smallest elements in sorted order.

# Insertion Sort

Starting at the base of the array sort the array from the base to the next index, increasing the index at each iteration. This is O(n^2) but O(n) in the best case (the array is already sorted).

> [!Danger] Missing how the insertion works
> - Missing: the actual step. Take `arr[i]`, shift every larger element of the sorted part one to the right, then put it in the gap.
> - Missing: the worst case is reverse sorted, with $\frac{n(n-1)}{2}$ comparisons and shifts. The average is about half of that, so still $\Theta(n^2)$. Memory is $O(1)$.
> - Missing: it is stable, and a good choice for small or nearly sorted arrays.
> - Missing: the loop invariant. Before iteration `i`, `arr[0..i-1]` contains the first `i` *original* elements in sorted order, not the `i` smallest like selection sort.

# Merge Sort

This is a recursive sorting algorithm. We take an unordered array of n elements and repeatedly divide the array in half until we are only left with single elements. A single element array is sorted so we merge these elements together with their most recent pair (an element is merged with the element it was just in a subarray with a step before), and we can continue merging the subarrays all our merged and we get back a sorted array. To sort the subarrays with more than 1 element, we just compare a\[i] with b\[i] and put the smallest first. The time complexity is O(nlog(n)) because we get n subarrays of one element, then it takes log(n) merges to reconstruct the sorted array.

> [!Danger] The merge needs two indices
> - Wrong: comparing `a[i]` with `b[i]` moves through both halves together. We compare `a[i]` with `b[j]`, copy the smaller one, and advance only that index. When one half runs out we copy the rest of the other.
> - Wrong: it is $\log(n)$ *levels* of merging, not $\log(n)$ merges (there are $n-1$ merges). Each level costs $\Theta(n)$, so we get $\Theta(n\log(n))$ in every case.
> - Missing: it needs $O(n)$ extra memory for the temp array. [[(05) Recursion]] says $O(\log(n))$, but that is only the call stack.
> - Missing: the lower bound. The decision tree of any comparison sort needs $n!$ leaves, so its height is at least $\log(n!) \in \Omega(n\log(n))$. Hence no comparison sort beats merge sort in the worst case.

# Recurrences

To get a closed form formula for the time complexity of a recursive function we can 'unroll' the formula until we hit a base case and then write the formula in terms of that base case.

> [!Danger] Missing the steps
> - Missing: write the recurrence first. A base case $T(1) = b$, then $T(n)$ = (number of subproblems) $\cdot\ T$(size of each) + non-recursive cost.
> - Missing: unroll until you see the pattern after $k$ steps, then solve for the $k$ that hits the base case. For binary search, $T(n) = c + T\left( \frac{n}{2} \right) = kc + T\left( \frac{n}{2^k} \right)$, and $k = \log_{2}(n)$ gives $O(\log(n))$.
> - Missing: the common ones. $T(n) = T(n-1) + c$ is $O(n)$, and $T(n) = 2T\left( \frac{n}{2} \right) + cn$ is $O(n\log(n))$. We prove these using strong induction.

> [!Tip] Counting loops
> When there is no recursion we count how many times the loop body runs. Look at how the loop variable changes:
> - `i++` up to $n$ runs $n$ times, so $O(n)$.
> - `i *= 3` up to $n$ is at $3^k$ after $k$ steps. It stops once $3^k \geq n$, so $k = \log_{3}(n)$, which is $O(\log(n))$. The base does not matter, as changing it only multiplies by a constant.
> - `i * i < 6n` stops once $i \geq \sqrt{6n}$, so $O(\sqrt{n})$.
>
> Then for more than one loop:
> - Separate loops *add*, so the biggest one wins.
> - Nested loops *multiply*, if the inner loop always runs the same number of times. For example, an outer loop that doubles `i` up to $9n$ with an inner loop of $n^2$ is $O(n^2\log(n))$.
> - If the inner loop depends on the outer one, add up the inner counts instead. For selection sort, the inner loop runs $n-1$ times, then $n-2$, and so on down to 1:
> $$
> (n-1) + (n-2) + \cdots + 1 = \frac{n(n-1)}{2} \in O(n^2)
> $$
>
> Watch for a `return` inside the loop, as it might stop after a constant number of steps no matter how big $n$ is.
>
> Also, $O$ is an upper bound, $\Omega$ is a lower bound, and $\Theta$ means both. So merge sort is $\Theta(n\log(n))$, and saying it is $O(n^2)$ is true but not a *tight* bound.

# Trees

A full tree means every node in the tree has either 0 or 2 children. A complete tree means every level except for the bottom level is full, and all the leaf nodes on the bottom level are to the left. A perfect tree has all of its levels full, the total number of nodes is given by $2^{h+1}-1$. A level order traversal goes left to right top to bottom, an in order traversal goes LEFT ROOT RIGHT and if the tree is a BST this returns the sorted data of three. A post order traversal is ROOT LEFT RIGHT and processes the root data before the children, a pre order traversal is LEFT RIGHT ROOT and processes the children data before the root. 

> [!Danger] Pre order and post order are swapped
> - Wrong: *pre* order is ROOT LEFT RIGHT (root before its children) and *post* order is LEFT RIGHT ROOT (root after its children). Level order needs a queue.
> - Missing: BSTs. Smaller keys go left and larger keys go right. Find, insert, and remove are all $O(height)$, which is $O(n)$ in the worst case when the tree is just a chain.
> - Missing: BST removal. With no children just remove it, with one child replace it with that child, with two children replace it with its predecessor (right-most node of the left subtree) or successor (left-most node of the right subtree).
> - Missing: height is the longest path down to a leaf (one node is 0, an empty tree is -1), depth is the path up to the root.

> [!Tip] Where the tree running times come from
> *Traversals are $\Theta(n)$.* The function is called once for each of the $n$ nodes and once for each null child. A tree with $n$ nodes has $2n$ child pointers, and $n-1$ of them point to nodes, so $n+1$ are null. That is $2n+1$ calls with $O(1)$ work each. Level order is also $\Theta(n)$, as each node is enqueued and dequeued once. Finding the height is a post order traversal, so it is $\Theta(n)$ too.
>
> *BST operations are $O(height)$.* Each comparison moves us down one level, so we make at most $height + 1$ comparisons. Find, insert, min, and max are all one trip down. Remove is also one trip, as we find the node and then keep going down to its predecessor.
>
> So what is the height?
> - Balanced: a tree of height $h$ holds at most $2^{h+1}-1$ nodes, as each level can double. Solving for $h$ gives about $\log_{2}(n)$, so everything is $O(\log(n))$.
> - Chain: inserting sorted data like 1, 2, 3, 4, 5 always goes right, so the height is $n-1$. This is just a linked list, so everything is $O(n)$.
>
> For example, with 1000 nodes a complete tree needs at most 10 comparisons, but a chain can need 1000.

# AVL Trees

AVL trees are BSTs that have built in balancing functionality to keep the height to node ratio low. Each node in an AVL tree has a field that tracks the balance of the node, this is usually a number that is -2, -1, 0, 1, or 2. In AVL trees the height of subtrees are only allowed to differ by at most 1, and when they become unbalanced the AVL tree can do rotations to rebalance the tree. For a RR imbalance we a left rotation around the root of the subtree, for a LL we do a right rotation, for a LR we do a left rotation and then a right rotation, for a RL we do a right rotation then a left rotation. Insertion is log(n) because the tree is 'balanced' unlike with a normal tree that can have a runaway subtree causing O(n) insertion. Similarly it is log(n) to remove a node as we need to find the node, replace with its successor / predecessor then rebalance.

> [!Danger] Missing how to spot each case
> - Missing: the balance is height(right) - height(left). A valid tree only has -1, 0, or 1, and a 2 or -2 is what triggers the fix.
> - Missing: how to name the imbalance. The sign at the critical node gives the first letter (+ is R, - is L) and the sign of its child on that side gives the second.
> - Missing: what each rotation is around. For LR, rotate left around the *child*, then right around the critical node. RL is the mirror of this.
> - Missing: an insertion needs at most one fix (so at most 2 rotations), but a removal can need $O(\log(n))$ fixes on the way up.
> - Missing: why the height is $O(\log(n))$. The minimum number of nodes is $N_{h} = 1 + N_{h-1} + N_{h-2} > 2N_{h-2}$, which gives $h < 2\log(n)$.

> [!Tip] Where the AVL running times come from
> *A rotation is $O(1)$.* It only changes a few pointers. The subtrees move as whole pieces, so it does not matter how big they are.
>
> *Find is $O(\log(n))$.* It is the same as a BST, so $O(height)$, but now the height is always less than $2\log(n)$.
>
> *Insert is $O(\log(n))$.* We go down to find the spot, $O(\log(n))$, then come back up updating the balances, $O(\log(n))$, and do at most one fix, $O(1)$. These happen one after another so we add them.
>
> *Remove is $O(\log(n))$.* This time there could be a fix at every level on the way up, but that is still only $O(\log(n))$ fixes at $O(1)$ each.
>
> Hence the worst case for all three is $O(\log(n))$, which a regular BST cannot promise.

# BTrees

BTrees are basically just fat BST's where the branching factor is maximized to fit as many keys on a block as possible (a block being a memory read). This is done because memory reads are expensive and slow, and it is easier to iterate over the keys than do a memory read for each node like we would with a BST. For an 'm' arity Btree, the branching factor is m, and each internal node can have no more than m-1 keys and up to m children, each node must have more than $\left\lceil  \frac{m}{2}  \right\rceil$ keys though with the exception of the root node which can have between $[1, m-1]$ keys. All leafs in a BTree must also be on the same level.

> [!Danger] Minimum number of keys
> - Wrong: a non-root node needs at least $\left\lceil \frac{m}{2} \right\rceil - 1$ keys. $\left\lceil \frac{m}{2} \right\rceil$ is the minimum number of *children* of an internal node, and keys = children - 1. So for $m=5$ we have 2 to 4 keys.
> - Wrong: the expensive reads are *disk* reads, where one node fills one disk block (page).
> - Missing: search is $O(m \cdot height)$ comparisons, but only $O(\log_{m}(n))$ disk reads.
> - Missing: insertion always starts at a leaf. If the leaf is full, split it and send the median key up, which can repeat up to the root. The tree only gets taller when the root splits.

> [!Tip] Where the B-tree running times come from
> Each level we go down is one disk read, so the number of disk reads is at most $height + 1$. Each level multiplies the number of nodes by up to $m$, so the height is $O(\log_{m}(n))$ instead of $O(\log_{2}(n))$.
>
> For example, if $m=1001$ and every node is full, the root holds 1000 keys, the next level holds about a million, and the level after that about a billion. So we can find one key in a billion with 3 disk reads, whereas a balanced BST would need about 30.
>
> Inside each node we do a linear search through at most $m-1$ keys, which is $O(m)$. So the total is $O(m \cdot height)$ comparisons, but these happen in memory and are cheap compared to a disk read.
>
> Insertion goes down one path to a leaf, and if nodes split, the splits go back up that same path. So it also only visits $O(\log_{m}(n))$ nodes.

# Hashing and Hash Tables

We can use arrays to implement hash tables, where we use certain parts of the element type we are storing to construct a 'key' for each element, we then use a hash function that maps that key to an array index where can store that element. Hash tables are intended for quick O(1) lookup when memory is not that big of a concern, because to be optimal the 'load factor' of our hash table should be less than 1/2, specifically, the array should have ideally twice as many slots as the max amount of elements we would store. The size of our array should be made a prime number because in our hash function we take the modulo of the array capacity, and when this is a prime it reduces the number of collisions. The hash function we use should be deterministic and should map to the same index every time, but we want to minimize duplicate hashes (we dont want two different keys to have the same hash), but this is not something we can entirely avoid so we can use linear probing and or another second hash function to rehash a key if we have a collision. We can also use separate chaining which lets us have a linked list at each index where we can attach collisions at the end of the linked list instead of probing. If we are trying to conserve memory then the best approach is to use a sorted array to store data as this is still fast (O(log(n)) for find but doesnt need as much memory. 

> [!Danger] Double hashing and removal
> - Wrong: the second hash function does not rehash the key, it gives the *step size*. Probe $p$ looks at $(h_{1} + p \cdot h_{2}) \pmod{\text{capacity}}$, and $h_{2}$ can never be 0.
> - Wrong: a sorted array only has a fast find. Insert and remove are $O(n)$, so it is only a good choice if the data rarely changes.
> - Missing: quadratic probing, where probe $p$ looks at $h + p^2$. This avoids the primary clustering of linear probing but has secondary clustering, and it can fail to find a free slot when the load factor $\lambda > \frac{1}{2}$. Separate chaining still does well with $\lambda > 1$.
> - Missing: removal with open addressing needs a *tombstone*, otherwise later searches stop early at the gap. Too many tombstones means we should rehash, which is $O(n)$.

> [!Tip] Where the hash table running times come from
> Computing the hash is $O(1)$, so the real cost is the number of slots we check. Find, insert, and remove all start with this same search.
>
> *On average it is $O(1)$.* Suppose the keys are spread evenly and the table is half full. Then each slot we check has about a $\frac{1}{2}$ chance of being empty, so we expect around $1 + \frac{1}{2} + \frac{1}{4} + \cdots = 2$ checks (a bit more for linear probing because of clustering). This depends on the load factor $\lambda$ and not on $n$, which is why we keep $\lambda \leq \frac{1}{2}$. At $\lambda = 0.9$ it is already around 10 checks, and around 50 for linear probing.
>
> With separate chaining the average list has $\lambda$ elements, so this is also $O(1)$ as long as $\lambda$ stays constant.
>
> *In the worst case it is $O(n)$.* If every key hashes to the same index we get one long cluster, or one linked list with all $n$ elements, and we have to search through all of it.
>
> Rehashing is $O(n)$ as every element needs to be inserted again. If we double the capacity each time then this is $O(1)$ amortized per insertion.

> [!Tip] Which dictionary should we use
> These are all worst cases:
>
> | Structure | Insert | Remove | Find |
> | --- | --- | --- | --- |
> | Unordered array | $O(1)$ | $O(n)$ | $O(n)$ |
> | Ordered array | $O(n)$ | $O(n)$ | $O(\log(n))$ |
> | Unordered linked list | $O(1)$ | $O(n)$ | $O(n)$ |
> | Ordered linked list | $O(n)$ | $O(n)$ | $O(n)$ |
> | BST | $O(n)$ | $O(n)$ | $O(n)$ |
> | AVL tree | $O(\log(n))$ | $O(\log(n))$ | $O(\log(n))$ |
> | Hash table | $O(n)$ | $O(n)$ | $O(n)$ |
>
> - Unordered: insert just adds to the end (or the front of a list), but find has to check everything, and remove needs to find it first.
> - Ordered array: binary search halves the array each time so find is $O(\log(n))$, but insert and remove have to shift elements over.
> - Ordered linked list: we cannot jump to the middle, so there is no binary search and find is still $O(n)$.
> - BST: it could be a chain.
> - AVL tree: the height is always $O(\log(n))$. This is the only one with $O(\log(n))$ for all three.
> - Hash table: the worst case is bad, but the *average* is $O(1)$ for all three.
>
> So, use a hash table if we only need fast lookups on average. Use an AVL tree if we need a guaranteed worst case or the data in sorted order, as a hash table does not keep any order.

# Heaps / Priority Queue

Heaps are a partially ordered binary tree, we can either have a max or a min heap, where the root is the smallest / largest element in the tree. In heaps because they are partially ordered we cant search as the parents are only guaranteed to be at least as big or at least as small as their children. We can implement heaps using an array and mapping each node to an index using a level order traversal. Heaps are complete trees. To insert we first insert our node in the first available index, then let it heapify up the tree for O(log(n)) insertion time. For removal we swap the root of the tree with the last index then let it heapify down for O(log(n)) removal time. To build a heap from an unordered array we can use Floyd's method to just call heapify down on the left half of the array (0 to midpoint) until the 0 index is max/min.

> [!Danger] Floyd's method goes the other way
> - Wrong: start at the last non-leaf, index $\left\lfloor \frac{n}{2} \right\rfloor - 1$, and work back to index 0. Heapify down only works if both subtrees are already heaps. Going from 0 to the midpoint turns `[1,2,3,4]` into `[3,4,1,2]`, which is not a max heap.
> - Wrong: the order is flipped, a *max* heap has the largest at the root and a *min* heap the smallest.
> - Missing: the indices. The children of `i` are at `2i+1` and `2i+2`, and the parent is at `(i-1)/2`. When we heapify down a max heap we swap with the *larger* child (smaller for a min heap).
> - Missing: Floyd's method is $\Theta(n)$, whereas inserting one at a time is $O(n\log(n))$.
> - Missing: heapsort. Build a max heap, then repeatedly swap the root with the last element and heapify down. This is $O(n\log(n))$ with $O(1)$ memory, but it is not stable.

> [!Tip] Where the heap running times come from
> *Reading the min or max is $O(1)$*, as it is always at index 0.
>
> *Insert and remove are $O(\log(n))$.* Heapify up and heapify down move one level per swap, and a heap is a complete tree, so there are only about $\log_{2}(n)$ levels.
>
> *Searching is $O(n)$.* In a BST each comparison tells us which side to go to. In a heap we only know that the children are smaller (or larger), so the value could be on either side and we might need to check everything.
>
> *Floyd's method is $\Theta(n)$.* A node can only move down as far as its own height, and most nodes are near the bottom. About half of the nodes are leaves and do not move, a quarter move at most 1 level, an eighth at most 2, and so on:
> $$
> \frac{n}{4} \cdot 1 + \frac{n}{8} \cdot 2 + \frac{n}{16} \cdot 3 + \cdots \leq n
> $$
> Inserting one at a time is the other way around. Nodes move *up*, so the half of them at the bottom have the furthest to go, which is about $\frac{n}{2} \cdot \log(n)$ swaps. Hence $O(n\log(n))$.
>
> *Heapsort is $O(n\log(n))$.* It is $O(n)$ to build the heap, then $n$ removals at $O(\log(n))$ each.

# Disjoint Sets

We can use disjoint sets as a data structure to keep track of what elements are in a group. We can use an array to do this where each elements maps to an array index, and in the slot at that index the index of that elements parent is held. (This is the uptree implementation), we use -1 for the roots in the uptree, or we can do -1 * the size of that group. To do unions of disjoint sets we can either do union by size or union by height, in union by size we make the root of the smaller tree equal the root of larger tree (just make the root array value = the index of the larger root), in union by height we make the root of the shorter tree equal the root of the taller tree. We compare two elements by comparing their roots. With smart union we minimize the height to node ratio so we keep O(log(n)) find (getting the root of an element). 

> [!Danger] Missing path compression
> - What you wrote is right.
> - Missing: path compression. During a find, point every node on the path directly at the root, namely `return parent[x] = Find(parent[x]);`.
> - Missing: the cost with smart union and path compression. $m$ operations cost $O(m\log*(n))$, so $O(\log*(n))$ amortized each, which is basically constant. A single find can still be $O(\log(n))$, and with neither improvement it is $O(n)$.
> - Missing: union also updates the root value. For union by size the new root stores the sum of both sizes.
> - Missing: use path compression with union by *size*, as compressing changes the height but never the size.

> [!Tip] Where the disjoint set running times come from
> *MakeSet is $\Theta(n)$*, as we fill $n$ slots with -1.
>
> *The simple array.* Each slot stores its set's representative. Find is one lookup so it is $O(1)$, but union has to go through the whole array and relabel every element of one set, so it is $\Theta(n)$.
>
> *Uptrees.* Find walks up to the root, so it is $O(height)$. Union is 2 finds and then one change to the array, so it costs the same as find. With no smart union the tree can be a chain, so both are $O(n)$.
>
> *Smart union makes the height $O(\log(n))$.* With union by size, a node only gets one step deeper when its tree is attached to a tree that is at least as big. So each time this happens the size of its tree at least doubles. We can only double $\log_{2}(n)$ times before we reach all $n$ elements, so no node is deeper than $\log_{2}(n)$.
>
> *Path compression makes it $O(\log*(n))$ amortized.* The first find pays for the walk up, but then everything on that path points straight to the root, so the next finds are short. Here $\log*(n)$ is how many times we can take the $\log$ before we reach 1, which is only 5 even for $2^{65536}$.

# Array Resizing

Array resizing can be very costly, and there are smart(er) ways to do it. Every time we need a bigger array we need to copy all of our old elements into that bigger array which is O(n), so if we increase only by 1 each time (or by some constant factor) over n insertions we get O(n^2). But, if we double the size of our array each time we get O(1) amortized over n insertions. (not super sure why).

> [!Danger] Why doubling is constant
> - Wrong: "constant factor" should be constant *amount*. Adding 10 slots each time is still $O(n^2)$, but multiplying by a constant factor is exactly what doubling does.
> - Why it works: over $n$ insertions, doubling copies $1 + 2 + 4 + \cdots + \frac{n}{2} < n$ elements. Adding the $n$ insertions themselves gives less than $2n$ total work, and $\frac{2n}{n}$ is $O(1)$ each.
> - Missing: the one insertion that triggers the resize is still $O(n)$, but there are only about $\log_{2}(n)$ resizes.

> [!Tip] Growing by 1 vs doubling
> Inserting into an array with space is $O(1)$. The expensive part is copying, as a resize needs to copy every element we already have. So to compare the two, we count the total copies over $n$ insertions.
>
> For example, here are 8 insertions starting with a capacity of 1:
>
> | Insertion | Copies (+1) | Copies (doubling) |
> | --- | --- | --- |
> | 1 | 0 | 0 |
> | 2 | 1 | 1 |
> | 3 | 2 | 2 |
> | 4 | 3 | 0 |
> | 5 | 4 | 4 |
> | 6 | 5 | 0 |
> | 7 | 6 | 0 |
> | 8 | 7 | 0 |
> | Total | 28 | 7 |
>
> *Growing by 1.* The new array only has space for the one element we are inserting, so it is full again right away. Hence *every* insertion needs a resize, and each one copies one more element than the last:
> $$
> 1 + 2 + 3 + \cdots + (n-1) = \frac{n(n-1)}{2} \in O(n^2)
> $$
> Dividing by the $n$ insertions gives $\frac{n-1}{2}$ copies each, so $O(n)$ amortized.
>
> *Doubling.* After a resize half of the array is empty, so the next resize is a long way off. Each resize copies twice as much as the last, but we also wait twice as long for it. When $n$ is a power of 2, the copies are:
> $$
> 1 + 2 + 4 + \cdots + \frac{n}{4} + \frac{n}{2} = n - 1
> $$
> To see why this stays below $n$, read it backwards. Start with $\frac{n}{2}$, then add half of that, then half again. Each step only covers half of the distance left to $n$, so we never reach it. Dividing by the $n$ insertions gives less than 1 copy each, so $O(1)$ amortized. If $n$ is not a power of 2 the copies are still less than $2n$, so nothing changes.
>
> With $n = 1024$ insertions, growing by 1 makes 523,776 copies and doubling makes 1,023.
>
> *Another way to see it* is that the cheap insertions pay for the expensive one. Say we just grew from $k$ to $2k$ slots. The next resize copies $2k$ elements, but first we get $k$ insertions that need no copying. Spreading the $2k$ copies over those $k$ insertions is 2 copies each, no matter how big $k$ is.
>
> *What about growing by 10?* We only resize every 10th insertion, but the copies are still $10 + 20 + 30 + \cdots + n$, which is about $\frac{n^2}{20}$. The 20 is just a constant, so this is still $O(n^2)$. The gap between resizes needs to grow with the array, and adding a fixed amount never does this.
>
> Note that *amortized* means the total cost divided by the number of operations. One insertion can still cost $O(n)$, but it cannot happen often enough to matter.


# Graphs

A simple graph means it has no cycles or multi edges, a connected graph means there is a path from one node to any other node, a complete graph means each node has an edge with every other node. In a connected graph we can use the handshaking theorem to get that the sum of degrees of each vertex equals twice the number of edges. Also in a connected graph with n vertices we need at least n-1 edges to connect it.

We can implement a graph using either an adjacency matrix or an adjacency list, an adjacency matrix is an n x n matrix where each column / row corresponds to the edges of that vertex, that is a cell is 1 if the vertex has an edge with the corresponding row or column vertex, or 0 if not. 

An adjacency list is a hash table where each vertex maps to all of its edges which are stored as pointers to other vertices. 

> [!Danger] Simple does not mean acyclic
> - Wrong: a simple graph has no *self loops* or multi-edges, but it can have cycles (a triangle is simple). No cycles is an *acyclic* graph.
> - Wrong: the handshaking theorem holds for any undirected graph, it does not need to be connected.
> - Wrong: in an adjacency list each vertex in the hash table points to a doubly linked list of its incident edges, and a second hash table stores the edges.
> - Missing: a simple graph has at most $\frac{n(n-1)}{2}$ edges.
> - Missing: directed graphs. In-degrees and out-degrees each sum to $m$, and strongly connected means there is a directed path from any vertex to any other.
> - Missing: the costs:
>
> | | Matrix | List |
> | --- | --- | --- |
> | Space | $\Theta(n^2)$ | $\Theta(n+m)$ |
> | Check if $u, v$ are adjacent | $\Theta(1)$ | $\Theta(\min(\text{deg}(u), \text{deg}(v)))$ |
> | Get the neighbours of $v$ | $\Theta(n)$ | $\Theta(\text{deg}(v))$ |

> [!Tip] Where the graph running times come from
> Let $n$ be the number of vertices and $m$ the number of edges. Nearly every running time below comes from these three facts.
>
> First, *looking at the neighbours of every vertex once costs $2m$ with an adjacency list*. Vertex $v$ has $\text{deg}(v)$ neighbours in its list, and by the handshaking theorem:
> $$
> \sum_{v \in V} \text{deg}(v) = 2m
> $$
> Each edge is seen twice, once from each end. So visiting all $n$ vertices and looking at all of their neighbours is $n + 2m \in \Theta(n+m)$. We add instead of multiply because the $2m$ is the total over *all* vertices, not the cost of each one.
>
> Second, *the same thing costs $n^2$ with a matrix*. To find the neighbours of $v$ we scan its whole row, which is $n$ cells even if $v$ only has one neighbour. We have $n$ rows, so $n \cdot n = n^2$.
>
> Third, *$O(\log(m))$ is the same as $O(\log(n))$*. A simple graph has fewer than $n^2$ edges, so $\log(m) \leq \log(n^2) = 2\log(n)$, and we drop the constant.
>
> For example, the graph from the Kruskal's lecture has $n=8$ and $m=16$. A full traversal looks at $2 \cdot 16 = 32$ neighbours with a list, but $8 \cdot 8 = 64$ cells with a matrix. If the graph is dense then $m$ is already $\Theta(n^2)$, so the two are the same.

> [!Tip] Adding and removing vertices and edges
>
> | | Matrix | List |
> | --- | --- | --- |
> | Add an edge | $\Theta(1)$ | $\Theta(1)$ |
> | Remove an edge | $\Theta(1)$ | $\Theta(1)$ |
> | Add a vertex | $\Theta(n)$ amortized | $\Theta(1)$ amortized |
> | Remove a vertex | $\Theta(n)$ amortized | $\Theta(\text{deg}(v))$ |
>
> - Edges in a matrix: we only change the cells for $(u, v)$ and $(v, u)$.
> - Edges in a list: to add one, put a node at the front of both lists. To remove one, the edge table has pointers to both of its nodes, and the lists are *doubly* linked, so we can unlink them without searching.
> - Vertices in a matrix: a vertex is a whole row and column, so we change about $2n$ cells. If the matrix is full then copying it is $O(n^2)$, but doubling makes this $\Theta(n)$ amortized. When removing, the annotated slide also adds $m$ for going through the edge table.
> - Vertices in a list: a new vertex is one entry with an empty list. To remove one we unlink each of its $\text{deg}(v)$ edges at $O(1)$ each.

# BFS

Breadth first search gets us a minimal spanning tree of a graph / tree and is implemented using a queue. Basically, starting at some initial node visit the node, enqueue its children, dequeue the top of the queue, visit that node, enqueue its children and continue. Basically this visits all node of distance d from the source before visiting nodes of distance d+1. Edges between nodes we have already visited are labeled cross edges, edges between unvisited nodes are called discovery edges and these form a minimum spanning tree.

> [!Danger] Spanning tree, not a minimum one
> - Wrong: BFS ignores edge weights, so it gives *a* spanning tree and not the minimum one. What it does give is the shortest path from the source by number of edges.
> - Missing: only enqueue unvisited neighbours, and mark them as visited when they are *enqueued*. Otherwise a node can be enqueued twice.
> - Missing: one BFS only covers one connected component, so we restart from any unvisited vertex. The number of starts is the number of components.
> - Missing: the running time is $\Theta(n+m)$ with an adjacency list and $\Theta(n^2)$ with a matrix.

> [!Tip] How BFS works and its running time
> Mark the start as visited and enqueue it. Then, while the queue is not empty, dequeue a vertex $v$ and look at each of its neighbours. If a neighbour is unvisited, mark it and enqueue it. A queue is first-in first-out, so everything at distance $d$ comes out before anything at distance $d+1$, which is why BFS finds the path with the fewest edges.
>
> Now, counting the work:
> - Setup: label every vertex unvisited and every edge unexplored, $\Theta(n+m)$.
> - While loop: we only enqueue unvisited vertices and mark them right away, so each vertex is enqueued and dequeued exactly once. This is $\Theta(n)$.
> - For loop: it runs $\text{deg}(v)$ times for each $v$, so $2m$ times in total. This is $\Theta(m)$.
>
> Adding these gives $\Theta(n+m)$. With a matrix the for loop scans a row of $n$ cells for each of the $n$ vertices, so we get $\Theta(n^2)$.

# DFS

Depth first search gets us a minimal spanning tree of a graph / tree and is implemented using a stack. Basically starting at some initial node we visit the node, push its children, then pop the stack and visit that node and continue. Edges that lead to a node we have already visited are called back edges, but edges that lead to unvisited nodes are called discovery edges and these form the spanning tree.

> [!Danger] Spanning tree, not a minimum one
> - Wrong: same as BFS, this is *a* spanning tree and not the minimum one. The paths in it are not necessarily the shortest either.
> - Missing: what makes it depth first. We follow one path as far as it goes, then backtrack to the last junction. This is usually written with recursion, where the call stack is the stack.
> - Missing: in an undirected graph a back edge goes to an ancestor, so finding one means there is a cycle.
> - Missing: the running time is $\Theta(n+m)$ with an adjacency list and $\Theta(n^2)$ with a matrix. [[(12) Graph Traversal]] says $\Theta(n)$ for the matrix, but that is the cost per vertex.

> [!Tip] How DFS works and its running time
> Mark $v$ as visited, then look at its neighbours one at a time. When we find an unvisited one we call DFS on it *right away*, before looking at the rest of $v$'s neighbours, and this is what makes it go deep. When a call runs out of neighbours it returns to the call before it, which is the backtracking.
>
> Now, counting the work:
> - Setup: label every vertex and edge, $\Theta(n+m)$.
> - Calls: we only call DFS on unvisited vertices, and the first thing it does is mark the vertex. So there is exactly one call for each vertex, $\Theta(n)$.
> - For loop: the call on $v$ loops $\text{deg}(v)$ times, so $2m$ times in total, $\Theta(m)$.
>
> This is the same sum as BFS, as a stack only changes the *order* we visit in and not how much work we do. Likewise, a matrix makes it $\Theta(n^2)$.

# Topological Sort

Get the in-degree of each vertex, make a queue and add all the vertices with in-degree 0, dequeue a vertex from that queue... I forget

> [!Danger] The part you forgot
> - After dequeuing a vertex, output it, then reduce the in-degree of every vertex it points to by 1. Enqueue any that are now 0, and repeat until the queue is empty.
> - Missing: this only works on a directed *acyclic* graph. If the queue empties before all $n$ vertices are output then there is a directed cycle.
> - Missing: the running time is $\Theta(n+m)$ with an adjacency list and $\Theta(n^2)$ with a matrix. Also, it is a regular queue, [[(14) Dijkstra's Algorithm]] lists it as a priority queue.

> [!Tip] How topological sort works and its running time
> Think of the in-degree as the number of prerequisites that have not been output yet. In-degree 0 means nothing is blocking that vertex, so it is safe to output. Once we output it, it no longer blocks the vertices it points to, so we lower each of their in-degrees by 1.
>
> This is also why a cycle breaks it. Every vertex in a cycle is waiting for the one before it, so none of them ever reach 0 and they never enter the queue.
>
> Now, counting the work:
> - Finding the in-degrees: go through every adjacency list once, $\Theta(n+m)$.
> - Starting the queue: check every vertex for in-degree 0, $\Theta(n)$.
> - Main loop: each vertex reaches 0 only once, so there are $n$ dequeues. For each one we lower the in-degree of every vertex it points to. This adds up to $m$ and not $2m$, as a directed edge only leaves one vertex.
>
> In total we get $\Theta(n+m)$. With a matrix, finding the in-degrees means reading all $n^2$ cells, and each dequeue scans a row of $n$ cells, so we get $\Theta(n^2)$.

# Kruskal's algorithm

Creates a minimum spanning tree. Puts all the edges into a minheap, then at each iteration visits the nodes sharing that edge, marks those nodes as visited, then visit the nodes at the next min edge, if that min edge is connected a node we have already visited then that edge is skipped. Repeat until we have reached n-1 edges.

> [!Danger] Visited is the wrong check
> - Wrong: we only skip an edge if both of its endpoints are already in the *same component*. In the lecture example, after taking (A, B) we still need (B, C) even though B is visited, and later (B, E) joins two components where every node is already visited.
> - Missing: we check this using disjoint sets. If `Find(u) == Find(v)` skip the edge, otherwise take it and do `Union(u, v)`.
> - Missing: the running time is $O(m\log(m))$, which is the same as $O(m\log(n))$. Building the heap is $O(m)$, then there are up to $m$ removals at $O(\log(m))$ each.

> [!Tip] How Kruskal's works and its running time
> Go through the edges from lightest to heaviest. If an edge joins two different components keep it, if both ends are in the same component skip it as it would close a cycle. Stop once we have kept $n-1$ edges.
>
> In the lecture example we keep (A, B) 2, (B, C) 3, (G, H) 4, and (E, F) 5. Then we skip (A, C) 6, as A and C are already connected through B. Then we keep (B, E) 7, (C, D) 8, and (D, G) 9, for a total weight of 38.
>
> Now, counting the work:
> - Making $n$ disjoint sets: $\Theta(n)$.
> - Building the heap out of $m$ edges using Floyd's method: $O(m)$.
> - Removing the minimum: $O(\log(m))$ each, and up to $m$ times as the skipped edges need to be removed too. This is $O(m\log(m))$.
> - Disjoint sets: 2 finds for each edge we remove and $n-1$ unions in total, at $O(\log*(n))$ amortized each. This is basically $O(m)$.
>
> The removals are the biggest term, so the total is $O(m\log(m))$, and $\log(m) \leq 2\log(n)$ makes this $O(m\log(n))$. Sorting the edges in an array instead does not help, as the sort already costs $O(m\log(m))$.

# Prim's algorithm

Starting at an initial vertex, build a min heap out of its edges, visit the node along the minimal edge, remove that edge then insert the new edges going out of that node you just visited, take the new minimal edge and repeat until we get n-1 edges.

> [!Danger] Skip edges to visited nodes
> - Missing: if the minimal edge goes to a node we already visited, throw it away, otherwise we create a cycle. Only the edges we keep count towards $n-1$.
> - Missing: how it differs from Kruskal's. Prim's grows one connected tree, Kruskal's joins several components.
> - Missing: how it differs from Dijkstra's. Prim's heap is ordered by the weight of the *edge*, Dijkstra's is ordered by the total distance from the source.
> - Missing: the running time is $O(m\log(n))$. There are up to $m$ heap insertions at $O(\log(m))$ each, and $\log(m) \leq 2\log(n)$ as $m \leq n^2$.

> [!Tip] How Prim's works and its running time
> Split the vertices into two groups, those in the tree and those not in the tree yet. The heap holds edges going from the first group to the second. Remove the lightest one, and if its far end is not in the tree yet, add that vertex and insert its edges to unvisited vertices. This is safe because the lightest edge crossing between the two groups always belongs to some minimum spanning tree (the partition property).
>
> An edge can go stale while it sits in the heap. In the lecture example starting at A, we insert (A, C) 6 at the start, but reach C first through (B, C) 3. So when (A, C) comes out both of its ends are in the tree and we throw it away. The total weight is 38, the same as Kruskal's.
>
> Now, counting the work:
> - Looking at the neighbours of every vertex once: $\Theta(n+m)$.
> - Insertions: each edge is inserted at most once, namely when its first end joins the tree. So up to $m$ insertions at $O(\log(m))$ each.
> - Removals: each edge is removed at most once, so this is also $O(m\log(m))$.
>
> So the total is $O(m\log(m))$, which is $O(m\log(n))$ like before.

# Dijkstra 

Make a min heap / priority queue where the top is the distance to the source node, which at the start with be zero so it is at the top, the distance to unvisited nodes from the source is infinity. Then look at all the source node's edges, if the distance from the source to that node through that edge is less than the current distance (which should be infinity), update that distance to be the distance to the source (zero) plus the distance to that node (the edge weight), then let the heap heapify up and rebalance, then repeat with the source nodes children (its neighbours which are are now just below it on the heap) and so on... This makes a tree where a path from root to leaf is the shortest path from the source to that leaf node. 

> [!Danger] Take the minimum of the whole heap
> - Wrong: we do not just move on to the source's neighbours. We remove the source, then keep removing the minimum out of *all* the unreached vertices, which might not be a neighbour of the last one.
> - Missing: the general update. After removing $u$, for each neighbour $v$, if $d(v) > d(u) + l(u, v)$ then set $d(v) = d(u) + l(u, v)$ and set the predecessor of $v$ to $u$.
> - Missing: once a vertex is removed its distance is final (greedy). This is why it does not work with negative edge weights.
> - Missing: to get the actual path, follow the predecessors back from the target and reverse it. This works for every vertex, not only the leaves.
> - Missing: the running time is $O((n+m)\log(n))$ with an indexed heap. Without the index it is $O(n\log(n) + mn)$, as finding a vertex in the heap is $O(n)$.

> [!Tip] How Dijkstra's works and its running time
> Each vertex stores $d(v)$, the best distance we have found so far. Repeatedly remove the vertex $u$ with the smallest $d$ and check if going through $u$ improves any of its neighbours.
>
> Why is $d(u)$ final once $u$ is removed? Any other path to $u$ would have to go through a vertex still in the heap, and that vertex is already at least as far away as $u$. Adding more edges cannot make the path shorter, *unless* an edge is negative, which is exactly why negative weights break it.
>
> Now, counting the work:
> - Building the heap out of $n$ vertices: $O(n)$.
> - Removing the minimum: once for each vertex at $O(\log(n))$, so $O(n\log(n))$.
> - Updating distances: we check each edge when we remove its endpoints, so $O(m)$ checks. Each check can lower a distance, which means finding that vertex in the heap and then heapifying up for $O(\log(n))$.
>
> That find is what splits the running time into two cases. An *indexed* heap stores where each vertex is, so the find is $O(1)$:
> $$
> O(n + n\log(n) + m\log(n)) = O((n+m)\log(n))
> $$
> Without the index we need to search the whole heap, so the find is $O(n)$:
> $$
> O(n + n\log(n) + m(n + \log(n))) = O(n\log(n) + mn)
> $$
>
> To get a path we also store the predecessor of each vertex. In the lecture example starting at C, the predecessor of E is G, then F, then B, then C. Reversing this gives C, B, F, G, E.

> [!Tip] All of them side by side
> Other than Kruskal's, which just goes through the edges in order, these are all the same loop: take out the next vertex, then look at its neighbours. What changes is the structure we take from, and that decides the running time (with an adjacency list).
>
> | Algorithm | We take from | Running time |
> | --- | --- | --- |
> | BFS | Queue | $\Theta(n+m)$ |
> | DFS | Stack / recursion | $\Theta(n+m)$ |
> | Topological sort | Queue of in-degree 0 vertices | $\Theta(n+m)$ |
> | Kruskal's | Heap of all edges by weight | $O(m\log(n))$ |
> | Prim's | Heap of edges leaving the tree by weight | $O(m\log(n))$ |
> | Dijkstra's | Indexed heap of vertices by distance | $O((n+m)\log(n))$ |
>
> A queue or stack is $O(1)$ per operation, so it adds nothing. A heap is $O(\log(n))$ per operation, and this is where the extra $\log(n)$ comes from.

