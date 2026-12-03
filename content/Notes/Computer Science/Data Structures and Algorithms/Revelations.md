
## We need a queue to do level order on a BST
We cant jump to the sibling node in a BST, so to do a level order traversal we need to use a queue. That way when we dequeue a node to visit it we can enqueue its children, and when the visit is done the node at the top of the queue will be that node's sibling and not its children. 

```cpp
levelOrder(root):
    q = empty queue
    q.enqueue(root)
    while q is not empty:
        node = q.dequeue()
        visit(node)
        if node.left  != null: q.enqueue(node.left)
        if node.right != null: q.enqueue(node.right)
```

