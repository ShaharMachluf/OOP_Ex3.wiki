## Load & Save
this algorithms are using the class JsonParser. their goal is to enable loading and saving graphs from and o json files.

## Shortest Path
- this algorithm is used to find the "cheapest" path between 2 given nodes in the graph.
- to implement this algorithm we used Dijkstra's algorithm.
- https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm

## TSP
- this algorithm is used to find the "cheapest" path that is going through all the cities in a given city list.
- to implement this algorithm we used a greedy tsp algorithm in order for it to be able to run on large graphs.
- https://medium.com/ivymobility-developers/algorithm-a168afcd3611

## Center Point
- this algorithm finds the center point of the graph (a node that it's path to the farthest node from it is the "cheapest").
- to implement this algorithm we used the shortest path method.

## Plot Graph
- this algorithm plots the graph on the screen
- for this we used pygame 