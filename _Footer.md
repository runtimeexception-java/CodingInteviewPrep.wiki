If the union() operation can be augmented to return whether it was a no-op or not then we may not have to do a find() to find the cycles. In other words if we have
```java
interface UnionOutput<T> {
  Node<T> representative();
  boolean wasMerged();
}

interface UnionFind<T> {
  UnionOutput<T> union(Node<T> first, Node<T> second);
  Node<T> find(Node<T> element);
}

// Then the cycle finding can be 
// for each node
//   for each outgoing edge
//     if (union(node, child).wasMerged()) return true;
```