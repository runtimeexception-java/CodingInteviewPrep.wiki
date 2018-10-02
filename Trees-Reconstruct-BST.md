# Reconstruct a BST from PreOrder Traversal output.
The PreOrder traversal prints the root node at the very last. The first node is the root. The next node is going to be the left child or the right child. So if the next node is the left child it is going to be lesser than the root node. And we can keep adding children to the left as long as the nodes are lesser than the predecessor. When the node is not lesser than the predecessor, we need to find a node in the chain so far created such that the node under question lies between the node and its parent. Also as we try to find such a node, we do not need to keep track of the nodes which do not match this criteria. This is because they will not be processed anymore.

```java
Node<Integer> recreateFromPreOrder(Collection<Integer> preOrderList) {
  // For the sake of completeness consider null input list as well
  if (preOrderList == null)
    return null;

  Stack<Integer> stack = new Stack();
  Node<Integer> root;
  boolean first = true;
  for (Integer current : preOrderList) {
    Node<Integer> currentNode = new Node(current);
    // The first node is the root node
    if (root == null) {
      root = currentNode;
    }

    if (stack.size() == 0) {
      stack.push(currentNode);
      continue;
    }
    
    // If the current top of stack is greater than the node. 
    // Then this node is the left child of the top of stack.
    if (stack.peek().value() > current) {
      stack.peek().setLeft(currentNode);
      stack.push(currentNode);
      continue;
    }

    Node tos = stack.pop();
    for (; stack.size()!=0 && stack.peek().value() < current; tos = stack.pop()) { }
    if (stack.size() == 0) {
      stack.push(currentNode);
    }
    // We have found a situation where top of stack >= current && tos < current.
    else {
      tos.setRight(currentNode);
      stack.push(currentNode);
    }
  }
  
  return root;
}
``` 