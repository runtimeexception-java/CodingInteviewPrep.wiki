# BFS
## Using recursion
* Runtime: O(v+e)
* Code
```java
void breadthFirstSearch(Node root) {
  if (root == null)
    return;
  root.visit(); // or visit(root)
  breadthFirstSearch(root.left());
  breadthFirstSearch(root.right());
}
```
## Using Queues
``` java
/** 
* Instantiate a queue with the firs element in it.
* Keep popping, processing, and pushing children in until the queue is empty.
**/
void breadhFirstSearch(Node root) {
  if (root == null)
    return;
  Queue<Node> queue = new QueueImpl(); // some queue impl, can be linked list
  queue.add(root);
  while(queue.size() != 0) {
    Node element = queue.pop();
    if (element == null)
      continue; // either this or we have to gate the queue insert.
    element.visit();
    queue.add(element.left());
    queue.add(element.right());
  }
}