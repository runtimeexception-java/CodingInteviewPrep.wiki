# Reconstruct a BST from PreOrder Traversal output.
The PreOrder traversal prints the root node at the very last. The first node is the root. The next node is going to be the left child or the right child. So if the next node is the left child it is going to be lesser than the root node. And we can keep adding children to the left as long as the nodes are lesser than the predecessor. When the node is not lesser than the predecessor, we need to find a node in the chain so far created such that the node under question lies between the node and its parent. Also as we try to find such a node, we do not need to keep track of the nodes which do not match this criteria. This is because they will not be processed anymore.

```java
Node<Integer> recreateFromPreOrder(Collection<Integer> preOrderList) {
  // For the sake of completeness consider null input list as well
  if (preOrderList == null)
    return null;

  Stack<Integer> stack = new Stack();
  Node<Integer> root;
  for (Integer current : preOrderList) {
    Node<Integer> currentNode = new Node(current);
    // The first node is the root node
    if (root == null) {
      root = currentNode;
      // This is the only time that the stack is empty
      stack.push(root);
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
    // At this point either the stack is empty or the stack has the configuration that 
    // top of stack >= current & tos < current.
    // In the latter case, we need to set the current node as the right child of the tos, 
    // and add the current node as top of stack. 
    // In the former case, we have run out of elements which can be greater than this current element. 
    // Hence this current element is the right child of the last element removed from the stack.
    tos.setRight(currentNode);
    stack.push(currentNode);
  }
  
  return root;
}
``` 

# Recreate a BST from a PostOrder Traversal
In this situation the above problem solving technique can be applied. We can traverse the tree from the last element to the first element. The last element is the root element, and as long as we see that the next element (traversing from end to betginning), is greater than the tos, we can insert this element as the right child of the tos. When we see that the next element is not greater than the tos, we try to find a pair of elements in the stack such that poppedElement > currentElement > tos. In this case we set the currrentElement as the left child of the poppedElement, and push the currentElement into the stack. If we could not find such an element or the stack became empty. Then the currentElement has to be the last poppedElement's left child.
```java
void recreateFromPostOrderTraversal(List<Integer> postOrderList) {
  if (postOrderList == null || postOrderList.size() == 0)
    return null;
  Stack<Node<Integer>> stack = new Stack();
  Node<Integer> root;
  for (int i = postOrderList.size() - 1; i >= 0; i--) {
    Node<Integer> current = new Node(postOrderList.get(i));
    if (root == null) {
        root = current;
        stack.push(root);
        continue;
    }
    
    if (stack.peek().value() <= current.value()) {
      stack.peek().setRight(current);
      stack.push(current);
      continue;
    }
    
    Node<Integer> tos;
    for (tos = stack.pop(); stack.size() != 0 && stack.peek().value() >= current.value(); tos = stack.pop()) { }
    tos.setLeft(current);
    stack.push(current);
  }
  
  return root;
}
```