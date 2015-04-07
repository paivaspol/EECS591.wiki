# Algorithm Proposal

## Motivation

We know that Volley is great because it uses geo-location, data interdependency, and the access patterns to find the optimal locations to place data items. However, the issue with Volley is that it does not replicate the items. It only moves the items to the optimal location based on the access logs. Furthermore, since Volley is a centralized algorithm being run periodically, it cannot adapt to abrupt workload changes such as a the Slash Dot phenomenon.

We looked into two other algorithms that does dynamic replica placement. The first algorithm is a centralized approach algorithm, so it also has the same issue with handling abrupt workload changes. The second algorithm is implemented using a distributed heuristic, so there is not a centralized server involved. Since each server handles the replication individually, it can adapt to abrupt change in the workload better than the centralized solutions.

With the knowledge we know about different algorithms, we would like to combine the benefits of each algorithm in our solution.

## Proposed Solution

We combine the centralized algorithm with the distributed heuristic. Each server can replicate data using the distributed heuristic. Furthermore, after some amount of time, the access logs are aggregated to run Volley algorithm. Combining these two together would achieve replication with data placement at the optimal locations.

_Issues:_

1. _Cost keeps increasing:_ Since the data is replicated without deletion of unnecessary replicas, the cost of storing the data can be high. (Assuming that the cost of storing the data is not a fixed one time cost.)
2. _Storage Shortage:_ this issue is related to (1) because the algorithm replicates the data without deleting the data, the storage is going to be full at one point. 
3. _Adapting to **real** workload change or burst:_ Volley or a centralized algorithm have a better understanding of the overall access pattern because it is looking at the access log over a period of time. On the other hand the distributed algorithm looks at the current access pattern, so it can only capture the __real__ access pattern change by luck.

To deal with these issues, I suggest the following modifications to Volley:

1. Volley should be able to recommend a `DELETE` operation where the server should delete an object from its local storage. This operation handles issues (1) and (2). 
2. Volley should be able to recommend a `REPLICATE` operation where the server should replicate an object from one server to another server. This handles issue (3).
3. Volley should also consider the `cost` of transferring or replication an object. We use AWS cost model as the cost model. We would like to minimize the cost of handling data or we can assume that we do not want to transfer or replicate data if it is not necessary.

## System Design

1. _Server_ runs the distributed algorithm and stores the files.
2. _Aggregator_ retrieves the access logs from the server and triggers the algorithm.
3. _Algorithm Handler_ runs the algorithm and sends the request to the server as needed.