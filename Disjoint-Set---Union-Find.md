# Disjoint Set / Union Find
* This data structure is used to cluster elements together in groups.
* Every element belongs to a set. Each set has a representative element.
* The union() operation merges two sets. 
* The find() operation finds the representative element given any element of the set.
* It can be used to find if there is a cycle in a graph, where reachability is the criteria for set membership.
* If two elements have the same representative element then they are in the same disjoint set, and hence they are in the same connected component.
* The union() operation takes O(1) operation given the representative elements.
* The find() operation takes O(n) time.
```java
interface Node<T> {
  T value();
}

interface DisjointSet<T> {
  Node<T> union(Node<T> first, Node<T> second);
  Node<T> find(Node<T> element);
}

class DisjointSetImpl<T> implements DisjointSet<T> {
  Map<Node<T>, Node<T>> nodeMap = new HashMap<Node<T>, Node<T>>();

  Node<T> find(Node<T> element) {
    if (!nodeMap.containsKey(element))
      nodeMap.put(element, element);
    Node<T> node;
    for (node = element; node != map.get(node); node = map.get(node)) { }
    return node;
  }

  Node<T> union(Node<T> first, Node<T> second) {
    Node<T> representativeFirst = find(first);
    Node<T> representativeSecond = find(second);
    if (representativeFirst == representativeSecond) {
      return representativeFirst;
    }
   
    map.put(representativeFirst, representativeSecond);
    return representativeSecond;
  }
}
```

# Finding cycles
* Given a undirected / unweighted graph 
```java
interface Graph<T> {
  Collection<Node<T>> nodes();
  Collection<Node<T>> edgesFrom(Node<T> node);
}
```
We can try and find if adding an edge would cause a cycle or not. It would cause a cycle if we are trying to join two
nodes which have the same representative elements. Or in other words if two nodes which are not the same are in the same
connected component, then joining them would create a cycle since there already exists a path between these 2 nodes.
```java
boolean isCyclic(Graph<T> graph) {
  for (Node<T> node : graph.nodes()) {
    for (Node<T> child : graph.edgesFrom(node)) {
      // If the representatives are the same, then we have a cycle.
      if (find(node) == find(child))
        return true;
      else 
        union(node, child);
     }
   }
  return false;
}
```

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




