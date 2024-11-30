# Multi-Vector Search on RoarGraph
This is a wiki page for `Multi-Vector Search on RoarGraph`.

## Introduction

In today’s world, search systems face increasingly complex challenges due to the diversity of data and user needs. Traditional single-vector search methods, while effective in many scenarios, often fall short when dealing with high-dimensional, multi-modal, or semantically rich data. This repository introduces a powerful framework for multi-vector search, designed to excel in tasks such as cross-modal retrieval, document retrieval, and more.

## Why Multi-Vector Search?

1. Cross-Modal Retrieval

Cross-modal retrieval involves searching across different data modalities, such as text, images, and audio. In this context:
- A single vector representation may fail to capture the nuanced relationships between modalities.
- Multi-vector search allows the representation of complex queries using multiple vectors, each capturing different aspects of the input (e.g., semantic, structural, or contextual information).

2. Document Retrieval

For large-scale document retrieval:
- Single-vector representations may lose essential details, especially in long or multi-topic documents.
- Multi-vector approaches enable finer granularity, where each segment or facet of a document can be represented by its own vector, improving both recall and precision.

3. Neural Search and Dense Retrieval

Neural embeddings, often used in modern search systems, capture deep semantic meanings but can sometimes oversimplify relationships. Multi-vector methods:
- Leverage richer representations, enabling the system to align better with nuanced user intents.
- Offer robustness in ambiguous or multi-dimensional query spaces.

## Core Features of This Repository
- Multi-Vector Search Algorithms:
Efficient implementation of graph-based search tailored for multi-vector queries.
- Dynamic Beam Width:
A novel feature that dynamically adjusts the size of the priority queue (i.e., beam width) during the search process, optimizing quality and computational resources.
- Cross-Modal Capability:
Support for embedding-based retrieval across text, images, and other modalities.
- Advanced Indexing:
Incorporates bipartite and graph-based indexing for scalable and efficient search.

## Getting Started

To get started with this repository, explore the following sections:
1. [Installation Guide](https://github.com/ytj0604/multivector_roargraph?tab=readme-ov-file#getting-started--reproduce-experiments-in-the-paper):
Step-by-step instructions to set up the repository on your machine.
2. [Search Algorithms](https://github.com/ytj0604/multivector_roargraph/wiki/Function-SearchRoarGraph):
Detailed documentation on the algorithms implemented in this repository.
3. [Graph Indexing](https://github.com/ytj0604/multivector_roargraph/blob/roargraph_multivector_search/src/index_bipartite.cpp):
Insights into the indexing methods used for scalable search.
4. [SearchMultiVectorOnRoarGraph](https://github.com/ytj0604/multivector_roargraph/wiki/Function-SearchMultiVectorOnRoarGraph):
Learn about the core function powering multi-vector search.

## Contributing

Contributions to this repository are welcome! If you have ideas for improvements, feel free to open an issue or submit a pull request.
