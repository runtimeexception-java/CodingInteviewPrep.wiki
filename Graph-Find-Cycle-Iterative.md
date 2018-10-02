# Find cycle in the graph by doing DFS and using colored nodes.
* This is an algorithm from CLR.
* We mark each node as UNVISITED, VISITED, VISITING.
* When we encounter a VISITED node, we do not process it to prevent cyclical traversals.
* When we encounter a node which is UNVISITED, we start processing it by marking it VISITING. 
* Then we process its children, in the similar coloring fashion.
* When we are done processing an element, we mark it VISITED. 
* A node with no child elements is marked VISITED immediately.
* If we encounter a node which is VISITING, then we have found a cycle.
```java
/** 
* This class is immutable on creation and only works with a single graph.
* The hasCycle() can be called multiple times but it is not thread safe.
* The thread unsafe feature is only during the first creation part. The rest of the time once
* The answer has been computed, this class just returns the stored value;
**/
class CycleFinder {
  enum Status { VISITED, VISITING, UNVISITED };
  private final Map<Node, Status> statusMap = new Map<Node, Status>();
  private final Graph graph;
  private boolean wasComputed;
  private boolean hasCycle;
  private Set<Node> visited = new HashSet<Node>();

  private void setVisiting(Node node) {
    statusMap.put(node, Status.VISITING);
  }  

  private void setVisited(Node node) {
    statusMap.put(node, Status.Visited);
    visited.add(node);
  }

  private void getStatus(Node node) {
    statusMap.getOrDefault(node, Status.UNVISITED);
  }
  
  public CycleFinder(Graph graph) {
    this.graph = graph;
  }

  private boolean dfs(Node node) {
    Status status = getStatus(node);
    switch(status) {
      case Status.VISITING : return true;
      case Status.VISITED : return false;
      case Status.UNVISITED : 
          setVisiting(node);
          for (Node child : graph.edgesFrom(node)) { 
            if (dfs(child))
              return true;
          }
          setVisited(node);
          return false;
    }
  }

  @NotThreadSafe
  public boolean hasCycle(Graph graph) {
    if (wasComputed) 
      return hasCycle;
    
    // If the graph has multiple connected components, iterate till we have traversed
    // all the components.
    while(visited.size() != graph.nodes().size()) {
      // Find an element which has not been visited
      for (Node start : graph.nodes()) {
        if (getStatus(start).equals(Status.VISITED))
          continue;
        // Process as many nodes as possible.
        if (dfs(start)) {
          wasComputed = true;
          hasCycle = true;
          return true;
        }
      }
    }
   
    wasComputed = true;
    hasCycle = false;
    return false;
}
```