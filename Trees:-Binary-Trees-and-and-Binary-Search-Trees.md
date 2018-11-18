The readings for trees: 

https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees

provides a really clear explanation of data structures that are anything but intuitive. 

A Binary Tree is a data structure somewhat similar to a linked list, where nodes use pointers to connect to the other nodes. Linked lists typically have one link; there are also doubly linked lists, where the nodes point forward and backward.

With a binary tree, any node has the possibilty of up to two child links -- node.left and node.right. Whereas in a linked list the first node is called "the head", in a tree the first node is called "the root." Subsequent nodes form the branches; any node without any child nodes at all is called a "leaf" node. 

When drawing trees, we start at the root, and draw connection nodes below it, going down. Lines connecting the nodes are called "edges." 

The height of the tree is the count of edges from the root to the furthest leaf node.

A Binary Search Tree is a specialized binary tree. It is created following rules which optimize it for searching. Any new value is compared first the root (if there isn't yet a root, it becomes the root). If it is less than the root, it goes to the left; more than the root, it goes to the right. It follows the edges, testing its value against the value of subsequent nodes, until it reaches an appropriate slot, whether on a current leaf node, or a node with only one following edge. 

By creating rules in this way for inserting nodes, the "BST" optimizes for searches later on. Whereas the BigO for time for a search of a linked list is O(n), a BST search is only O(log(n)), because each iteration of the search effectively cuts the remaining nodes to search in half. 

There are several strategies for traversing a binary tree. These are not immediately intuitive. They tend to use recursion, putting nodes on the call stack in various orders, where they are then retrieved/popped off in specific ways. The "inOrder" strategy will return the BST set of values in order, from smallest to largest. I confess I don't understand the value of the other depth-first strategies, called pre-order and post-order. 

There is also breadth first traversing, in which nodes are examined left to right, level by level.
 