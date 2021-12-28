There is no center 
Grapgh connected: false
The distance from src=0 to dest=2 is 0.0 
The shortest path is 0>2
![](https://github.com/marwanhresh/EX3/blob/main/WhatsApp%20Image%202021-12-28%20at%2016.49.05.jpeg)

Center :10
Grapgh connected :true
The distance from src=1 to dest=11 is 1.654
The sortest path is : 1->9->11
![](https://github.com/marwanhresh/EX3/blob/main/WhatsApp%20Image%202021-12-28%20at%2016.50.56.jpeg)

Center 8
Graph connected: true 
The distance from src=2 to dest=1 is 1.5784
The shortest path is: 2->1
![](https://github.com/marwanhresh/EX3/blob/main/WhatsApp%20Image%202021-12-28%20at%2016.51.11.jpeg)

EX2:RESULTS:
Time analysis (average of shortest path, center):

a. size 1000: 10ms

b. size 10000: 80ms

c. size 100000: 670ms

d. size 1000000: 1.2 seconds
![](https://github.com/marwanhresh/EX3/blob/main/ex2.jpeg)


EX3:RESULTS:
Time analysis (average of shortest path, center):

save size 1000 took: 0.5882960620000001 seconds
save size 10000 took: 6.075032675 seconds
save size 100000 took: 55.629878526 seconds
save size 1000000 took: 499.512196316 seconds

https://github.com/marwanhresh/EX3/blob/main/WhatsApp%20Image%202021-12-28%20at%2016.51.56.jpeg

Results for center ->

A0 - (7, 6.806805834715163)

A1 - (8, 9.925289024973141)

A2 - (0, 7.819910602212574)

A3 - (2, 8.182236568942237)

A4 - (6, 8.071366078651435)

A5- (40, 9.291743173960954)

EX3:

def TSP(self, node_lst: List[int]) -> (List[int], float):

Finds the shortest path that visits all the nodes in the list
:param node_lst: A list of nodes id's
:return: A list of the nodes id's in the path, and the overall distance
def centerPoint(self) -> (int, float):

Finds the node that has the shortest distance to it's farthest node.
:return: The nodes id, min-maximum distance

Ex2:
public List<NodeData> shortestPath(int src, int dest) {
        var max = 1 + maxNodeID();
        var path = new int[max];
        var dist = new double[max];
        dijkstra(src, path, dist);

        if (dist[dest] == -1) {
            return  null;
        }

        List<NodeData> p = new ArrayList<>();
        var curr = dest;
        while (curr != src) {
            p.add(g.getNode(curr));
            curr = path[curr];
        }

        p.add(g.getNode(src));

        Collections.reverse(p);
        return p;
    }
