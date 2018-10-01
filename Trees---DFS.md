# PreOrder traversal
## Using recursion
```java
void preOrderTraversal(Node root) {
  if (root == null) 
    return;
  root.visit();
  preOrderTraversal(root.left());
  preOrderTraversl(rootl.right());
}
```
## Using stacks
```java
void preOrderTraversal(Node root) {
  Stack<Node> stack = new StackImpl();
  stack.push(root);
  while(stack.size() != 0) {
    Node element = stack.pop();
    if (element == null) 
      continue;
    element.visit();
    // It is important to push right first so that we process the left first
    stack.push(element.right());
    stack.push(element.left());
  }
}
```
## Post order traversal
### Using recursion
```java
void postOrderTraversal(Node root) {
  if (root == null)
    return;
  postOrderTraversal(root.left());
  root.visit();
  postOrderTraversal(root.right());
}
```
### Using stacks
The algorithm is as follows.
* Push down as many elements into the stack going left as possible.
* Then when we cannot go left anymore, try to see if we can go right, if the tos has a right child. 
* Starting from tos.right() go down the left tree as before adding elements to the stack.
* If we cannot go right, and cannot go left, pop the element and check if it is right child of current tos after popping.
* If so, keep popping till our stack is empty or the last element was a left child.
* Then try to enqueue the left tree of the right child again.

```java
// Go down the left tree and add elements to the stack for as long as possible
// then look at the top of stack and check if it has right children
// if it has right child then go down the left subtree of the right child as before
// if not then visit the node, then check if it is the right child of the parent (tos)
// if it is the right child then process the tos. then process the next tos till it is the right child
// if it is the left child then go to the right child of the parent and push the left subtree as before
void insertLeftTree(Node root, Stack<Node> stack) {
  for (Node current = root; current != null; current = current.left()) {
    stack.push(current);
  }
}

void processRightAncestors(Stack<Node> stack) {
  // No right children are present, and left has been processed.
  // So we can process the tos and we can go on processing the subsequent tos as long as the 
  // last processed element is the right child. 
  Node element;
  for (element = stack.pop(); stack.size() != 0 && element == stack.peek().right(); element = stack.pop()) {
    element.visit();
  }
	  
  // At this point this is the left child or the stack is empty
  // In either case, we visit the element.
  element.visit();
}

void postOrderTraversal(Node root) {
  insertLeftTree(root);
  // If the root was null the stack size would be 0
  while(stack.size() != 0) {
    // I know I am starting at the point where I cannot push any more nodes goind left.
	// In other words the tos node has its left children processed.
	// Check if the right children are present and hence needs to be evaluated.
	if (stack.peek().right() != null) {
	  insertLeftTree(stack.peek().right());
	}
	else { 
	  processRightAncestors(stack);
	  // If the last element processed was the left child then add the right subtree to the stack for
	  // future processing.
	  if (stack.size() != 0) {
	    insertLeftTree(stack.peek().right());
	}
  }
}  

```
## In Order traversal
### Using recursion
```java
void inOrderTraversal(Node root) {
  if (root == null)
    return;
  inOrderTraversal(root.left());
  root.visit();
  inOrderTraversal(root.right());
}
```
### Using stacks
* This algorithm is similar to the PostOrder processing with stacks. 
* We insert the left elements for as long as possible, then we process the top of stack and enqueue the left elements starting from the right child of the just processed node.
```java
void inOrderTraversal(Node root) {
  Stack<Node> stack = new StackImpl();
  // If the root is null, the stack becomes empty so we do not
  // have to do explicit null check at the beginning.
  insertLeftNodes(root);

  while(stack.size() != 0) {
    // TOS is the inorder successor since I cannot go left anymore meaning I have processed
    // the left child already.
    stack.peek().visit();
    insertLeftNodes(stack.pop().right(), stack);
  }
}

// Insert nodes into the stack going left from the root.
// If the root is null no elements are pushed.
void insertLeftNodes(Node root, Stack<Node> stack) {
  for (Node current = root; current != null; current = root.left())
    stack.push(current);
}
```











