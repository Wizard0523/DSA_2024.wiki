# DFS
I have found two contrasting ideas what DFS means:


***

https://en.wikipedia.org/wiki/Depth-first_search <br>
An algorithm for traversing a tree or graph. 

Starts at the root node. If it is a graph, then the root node is selected arbitrarily

How I believe it works, is it starts at the root and picks a branch to follow. At each intersection it continues following one branch to its deepest node, at which point it back tracks to the last intersection, and repeats this pattern.

A stack may be used to keep track of the nodes visited.


***

https://www.geeksforgeeks.org/depth-first-search-or-dfs-for-a-graph/

In contrast to what I thought above, this resource shows that each node adjacent to the root is visited first, then nodes adjacent to those nodes are visited next.
![image](https://github.com/user-attachments/assets/b0b14347-e5aa-4869-91a2-6196e207fe23) <br>


***
# Practice Problem
in Java, I need to make a Node class with a generic type (T)

### Generics:
https://www.geeksforgeeks.org/generic-class-in-java/ <br>


