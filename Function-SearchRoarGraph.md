## Overview

The SearchRoarGraph function performs a single-query nearest neighbor search on a pre-constructed projection graph. It leverages a priority queue to manage search nodes dynamically and ensures efficient traversal using node visitation tracking. This function is particularly suited for graph-based retrieval tasks, providing a balance between accuracy and performance.

## Function Signature

```cpp
std::pair<uint32_t, uint32_t> IndexBipartite::SearchRoarGraph(
    const float *query,
    size_t k,
    size_t &qid,
    const Parameters &parameters,
    unsigned *indices,
    std::vector<float> &res_dists
);
```

## Parameters
- query: A pointer to the query vector in float format.
- k: Number of nearest neighbors to retrieve.
- qid: Query ID (used for indexing results; not utilized in the current implementation).
- parameters: Configuration parameters for the search process.
- L_pq: Size of the priority queue used during the search.
- indices: Output array to store the IDs of the top k nearest neighbors.
- res_dists: Output vector to store the distances to the top k nearest neighbors.

## Core Logic

1. Initialization
- Priority Queue: Initializes a priority queue with a size of L_pq to store potential neighbors.
- Visited Nodes: Uses a visited list to track processed nodes and avoid revisiting them.
- Entry Point: Starts the search from a predefined projection entry point (projection_ep_).

2. Graph Traversal
- Expands the closest unvisited node from the priority queue.
- Prefetches data for neighboring nodes to optimize memory access.
- Computes the distance between the query and each neighbor and inserts valid neighbors into the priority queue.

3. Result Validation
- Ensures that the number of results in the priority queue is at least k.
- If not, throws an exception indicating insufficient results.

4. Result Extraction
- Retrieves the top k nodes from the priority queue.
- Stores their IDs in the indices array and their distances in the res_dists vector.

5. Cleanup
- Releases the visited list back to the pool to free up memory.

## Returns
A std::pair containing:
1. cmps: The number of distance comparisons performed during the search.
2. hops: The number of graph expansions (node visits) made during the search.

## Example Usage
```cpp
// Example: Single-vector search on a Roar graph
const float *query = ...;              // Query vector
size_t k = 10;                         // Top-10 nearest neighbors
size_t query_id;                       // Query ID
Parameters params;                     // Set up search parameters
params.Set<uint32_t>("L_pq", 50);      // Priority queue size
unsigned indices[k];                   // Output array for neighbor IDs
std::vector<float> res_dists(k);       // Output vector for distances

// Perform the search
std::pair<uint32_t, uint32_t> results =
index.SearchRoarGraph(query, k, query_id, params, indices, res_dists);
```

## Key Features
1. Graph-Based Search:
- Uses a pre-built projection graph for efficient neighbor exploration.
- Handles both sparse and dense graph structures.
2. Dynamic Priority Queue:
- The search relies on a priority queue to dynamically manage the closest unexpanded nodes.
3. Efficient Memory Access:
- Utilizes prefetching to minimize memory latency during graph traversal.
4. Robust Results:
- Ensures a minimum of k results for every query, throwing an exception if the condition is not met.

## Notes
- Performance: The use of a priority queue and prefetching makes the search highly efficient for high-dimensional datasets.
- Scalability: The function scales well for large graphs due to its systematic node expansion and visitation tracking.
- Error Handling: If the number of results is insufficient, a runtime exception is thrown, highlighting the discrepancy.