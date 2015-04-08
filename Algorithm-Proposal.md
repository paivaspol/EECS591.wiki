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

## Implementation Details

### `DELETE` Recommendation

`DELETE` should be recommended in two scenarios:

1. Remove the replica that was created by the distributed algorithm, but it is not necessary anymore. (The workload was a burst and the burst is gone.) 
2. Remove any stale replica.

To remove the replica that was created by the distributed algorithm, the server should look at the logs it gets from the current interval. The recommender should keep track of all the replications triggered by the distributed algorithm, in which the log entries are annotated with `DISTRIBUTED_REPLICATION`. The recommender knows when the data is replicated, so it can track how frequent the data is being accessed after the replication. If the data is not being accessed that often, under a threshold, it implies that the distributed replication was triggered because of a burst of access to that data item. With this information, the recommender should recommend the `DELETE` operation to the servers.

Dealing with stale replicas is trickier than removing replicas created from the distributed algorithm. This is because we have to keep track of all the replicas that have been created over time; requiring the recommender to maintain some state (not sure if this is desirable or not.) We should keep track of the server that handles the most load for each server. A naive implementation picks the server that has the most frequent access to an item. A better implementation would look into recent access pattern trends. If an item has not been accessed between two executions of Volley, we assume that the item is stale and we should remove all replicas in all the servers except the one that is most accessed. An alternative approach would be removing one replica at a time starting from the replica that is least accessed.

## System Design

1. _Server_ runs the distributed algorithm and stores the files.
2. _Aggregator_ retrieves the access logs from the server and triggers the algorithm.
3. _Algorithm Handler_ runs the algorithm and sends the request to the server as needed.