## Overview

SearchMultiVectorOnRoarGraph is a core function designed to perform multi-query search on a projected bipartite graph using dynamic priority queues. The function leverages graph-based search principles and dynamically adjusts the priority queue (PQ) size to optimize query results based on the budget constraints.

## Function Signature

```cpp
std::vector<std::pair<uint32_t, uint32_t>> IndexBipartite::SearchMultiVectorOnRoarGraph(
    std::vector<const float *> queries,
    size_t k,
    /* Not used */ size_t &qid,
    const Parameters &parameters,
    std::vector<std::vector<unsigned int>> &indices,
    std::vector<std::vector<float>> &res_dists
);
```

## Parameters

- queries: A vector of pointers to the query data, where each query is a float vector.
- k: Number of nearest neighbors to retrieve for each query (not directly used in the implementation but relevant for result validation).
- qid: (Unused) Query ID, potentially reserved for future extensions.
- parameters: Configuration parameters controlling the search process.
- min_pq: Initial PQ size for each query.
- max_pq: Maximum PQ size allowed.
- max_pq_size_budget: Total allowed size for all priority queues combined.
- indices: Output vector to store the IDs of the nearest neighbors for each query.
- res_dists: Output vector to store the distances of the nearest neighbors for each query.

## Core Logic
### Initialization
- Allocates priority queues for each query with an initial size of min_pq.
- Initializes visited lists and tags to track visited nodes for each query.
- Inserts an initial projection entry point (projection_ep_) into the priority queues for all queries.

### Search Process
1. Graph Traversal:
- Iteratively expands the nearest unvisited neighbors from the priority queue.
- For each neighbor, calculates the distance and inserts it into the priority queue if not already visited.
- Tracks the number of comparisons (cmps) and hops (graph expansions).
2. Dynamic Expansion:
- Dynamically increases the priority queue size for queries with significant gaps between the farthest and nearest distances, as long as the total PQ size budget is not exceeded.
3. Result Extraction:
- Collects the top results from the priority queues for each query.
- Records the neighbor IDs (indices) and distances (res_dists).
4. Clean-Up:
- Releases the allocated visited lists back to the pool.

### Termination
- Stops when:
- The total PQ size budget is exhausted.
- No queries meet the conditions for further expansion.

## Returns
A vector of pairs:
- Each pair contains:
- Number of comparisons performed for the corresponding query.
- Number of hops (graph expansions) performed for the corresponding query.

## Helper Functions and Lambdas
### get_increased_pq_size
A lambda function to define the strategy for increasing the PQ size dynamically. The current strategy doubles the size.
```cpp
auto get_increased_pq_size = [](size_t pq_size) {
    return pq_size * 2;
};
```

### search_query
A lambda function for conducting the graph search for a single query:
- Traverses the graph.
- Expands neighbors.
- Updates the priority queue dynamically.

## Example Usage
```cpp
// Example: Multi-vector search on a Roar graph
std::vector<const float *> queries = {...}; // Input queries
size_t k = 10;                              // Top-10 neighbors
size_t query_id;                            // Not used in the current implementation
Parameters params = {...};                  // Parameters setup
std::vector<std::vector<unsigned int>> indices(queries.size());
std::vector<std::vector<float>> res_dists(queries.size());

// Perform the search
std::vector<std::pair<uint32_t, uint32_t>> results =
index.SearchMultiVectorOnRoarGraph(queries, k, query_id, params, indices, res_dists);
```

## Notes
1. The function employs a graph-based search algorithm with dynamic PQ size adjustment to balance accuracy and computational efficiency.
2. It assumes a pre-built projection graph (projection_graph_) and an efficient distance metric (distance_).
3. PQ size expansion is controlled by configurable parameters to fit memory and runtime constraints.