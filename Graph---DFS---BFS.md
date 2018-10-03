# DFS
## Using recursion
```java
void dfs(Graph graph) {
  Set<Node> visited = new HashSet<Node>();
  while(visited.size() != graph.nodes().size()) {
    // Find an unvisited node
    for (Node start : graph.nodes()) {
      if (!visited.contains(node)) {
        dfs(start, graph, visited);
      }
     }
  }
}

void dfs(Node node, Graph graph, Set<Node> visited) {
  if (visited.contains(node) {
    return;
  }
   
  visit(node);
  visited.add(node);
  for (Node child : graph.edgesFrom(node)) {
    dfs(child, graph, visited);
  }
}
```

# Using stacks
The driver program remains the same, the internal dfs which needs to iterate over connected components
will now use a stack instead of the program stack.
```java
void dfs(Node node, Graph graph, Set<Node> visited) {
  if (visited.contains(node) {
    return;
  }
  
  Stack<Node> stack = new Stack<Node>();
  stack.push(node);
  while(stack.size() != 0) {
    Node tos = stack.pop();
    if (visited.contains(tos)) {
      continue;
    }
    
    visit(tos);
    visited.add(tos);
    for (Node child : graph.edgesFrom(tos)) {
      stack.push(child);
     }
  }
}  
```
# BFS using queue
```java
void bfs(Graph graph) {
  Set<Node> visited = new HashSet<Node>();
  while(visited.size() != graph.nodes().size()) {
    for (Node node : graph.nodes()) {
      if (visited.contains(node)) {
        continue;
      }
      
      bfs(node, graph, visited);
    }
  }
}

void bfs(Node node, Graph graph, Set<Node> visited) {
  if (visited.contains(node))
    return;
  Queue<Node> queue = new Queue<Node>();
  queue.add(node);
  while(queue.size() != 0) {
    Node top = queue.pop();
    if (visited.contains(top)) {
      continue;
    }
     
    visit(top);
    visited.add(top);
    for (Node child : graph.edgesFrom(top)) {
      queue.add(child);
    }
  }
}
```












