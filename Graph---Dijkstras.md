# Diskstras
* Single source shortest path.
* Cannot work with negative cycles.
* Cannot work with negative edge weights.
* Runtime 
 * The runtime depends on the time to find the least distance node.
 * The runtime also depends on the time to update each path.
 * If we use list to keep track of nodes, it is O(V * Sum(e_i)) = O(VE).
 * If we use a Heap to keep track of the vertices based on weight it is O(log(V)*e_i
## Algo
* Initialize the distance of each node to inf. The starting node is 0.
* Then iteratively find an unvisited node with shortest cost and mark that selected.
* Use that selected node to update the cost of the other unvisited nodes as 
  dist[target] = min(distance[target] + distance[selected], distance[target])
* Continue till we have selected the end node, then the distance is the min path length.
* To maintain the path information, maintain a prev[] data, and every time we select update a distance, we set the predecessor as the node from which we updated.

```java
interface Path<T> implements Collection<T> { }

interface Edge<T> {
  Node<T> to();
  Node<T> from();
  Integer weight();
}

Path<Node> diskstras(Graph graph, Node start, Node end) {
  Map<Node, Integer> dist = new HashMap<Node, Integer>();
  Map<Node, Node> pred = new HashMap<Node, Node>();
  Set<Node> visited = new HashSet<Node>();
  dist.put(start, 0);
  for (Node current = start; current != null && current != end; current = select(dist, )) {
    for (Edge edge : graph.edgesFrom(current)) {
      Integer existingDistance = dist.getOrDefault(edge.to(), Integer.MAX_VALUE);
      Integer possibleUpdate = dist(current) + edge.weight();
      if (existingDistance > possibleUpdate) {
        dist.put(edge.to(), possibleUpdate);
        pred.put(edge.to(), current);
      }
     }
  }
  
  if (current == null) {
    // No paths exist;
    return null;
  }
   
  return constructPath(pred, start, end);
}

Node select(Map<Node, Integer> distances, Set<Node> visited) {
  return distances.entrySet().stream()
                             .filter(entry -> !visited.contains(entry.getKey()))
                             .min((e1, e2) -> Integer.compare(distances.getOrDefault(e1.getValue(), Integer.MAX_VALUE),
                                                              distances.getOrDefault(e2.getValue(), Integer.MAX_VALUE))
                             .findFirst()
                             .get(); 
}

Path<Node> constructPath(Map<Node, Node> predecessors, Node start, Node end) {
  List<Node> path = new ArrayList();
  Node current 
  for (current = end; current != null && current != start; current = predecessors.get(current)) {
    path.addFirst(current);
  }

  if (current == null) {
    throw new MalformedPathException();
  }
 
  path.addFirst(current);
  return new PathImpl(path);
}
```