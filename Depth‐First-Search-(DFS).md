# DFS
I have found two contrasting ideas what DFS means:


***
Resources provided in class:

https://en.wikipedia.org/wiki/Depth-first_search <br>
An algorithm for traversing a tree or graph. 

Starts at the root node. If it is a graph, then the root node is selected arbitrarily

How I believe it works, is it starts at the root and picks a branch to follow. At each intersection it continues following one branch to its deepest node, at which point it back tracks to the last intersection, and repeats this pattern.

A stack may be used to keep track of the nodes visited.


### Example of DFS in a graph:
https://visualgo.net/en/dfsbfs <br>
![image](https://github.com/user-attachments/assets/32fc0821-0cf1-444a-a9b9-4f17e3eda099) <br>
first we start at node 0 and try the edge that leads to 1. From 1 we try the edge that leads to 2. From 2 we try the edge that leads back to 1. We discover that 1 has already been visited, so next we try the edge that leads to 3.

We travel from node 0 to 5 in a straight line, then backtrack to 2 where there is an unexplored edge; and finally, we go back to the source to explore the edge to node 4. In this way we shoot off in a direction and follow it as far as possible before backtracking to the nearest split, at which point we follow that till its terminal, and then backtrack till we have explored all paths.

Questions: <br>
* At each node do we try all of the edges, including the edge leading to the previous node? In the example above at node 2 we try the edge that leads back to 1, but since the node has already been visited we try another edge. Do we do this at every node?



***
I found this in my own research, and I'm putting it here because it contrasts what the class resources say, but I will assume the class resources to be accurate.

https://www.geeksforgeeks.org/depth-first-search-or-dfs-for-a-graph/

In contrast to what I thought above, this resource shows that each node adjacent to the root is visited first, then nodes adjacent to those nodes are visited next.
![image](https://github.com/user-attachments/assets/b0b14347-e5aa-4869-91a2-6196e207fe23) <br>


***
# Practice Problem
in Java, I need to make a Node class with a generic type (T)

### Generics:
https://www.geeksforgeeks.org/generic-class-in-java/ <br>


