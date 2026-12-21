---
title: "My Understanding of Indexes in Vector Databases: Flat Index, ANN, HNSW, HFresh"
author: praveenreddy_c
author_url: "https://medium.com/@mailpraveenreddy.c"
published: 2026-06-01
source: Medium
source_url: "https://medium.com/@mailpraveenreddy.c/my-understanding-of-indexes-in-vector-databases-flat-index-ann-hnsw-hfresh-20064f5f2a56"
reading_time: 8 min read
---



https://medium.com/@mailpraveenreddy.c/my-understanding-of-indexes-in-vector-databases-flat-index-ann-hnsw-hfresh-20064f5f2a56




<img width="640" height="427" alt="image" src="https://github.com/user-attachments/assets/95ac2b98-9b50-4195-a91d-eb3d4e11b702" />


<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/6a26617b-7ae1-4ab1-92f7-0a0ca8e05e6d" />



<img width="640" height="427" alt="image" src="https://github.com/user-attachments/assets/d754f539-82f0-4d72-95ba-31bb1c906068" />

<img width="810" height="389" alt="image" src="https://github.com/user-attachments/assets/5ae87b96-3b75-4a2b-98bd-aecb673131fd" />
<img width="841" height="295" alt="image" src="https://github.com/user-attachments/assets/f42a26ef-16dc-4802-95e5-7752bb9f49a6" />
<img width="766" height="409" alt="image" src="https://github.com/user-attachments/assets/fa31a252-0ad5-4762-ba0e-66f084f0ba48" />
<img width="848" height="525" alt="image" src="https://github.com/user-attachments/assets/e185e20b-c78c-4d19-8787-2d28b3a50929" />
<img width="847" height="336" alt="image" src="https://github.com/user-attachments/assets/a8218acf-d03c-4f17-b836-286b578e7bf9" />
<img width="1280" height="798" alt="image" src="https://github.com/user-attachments/assets/01f998b8-bbc4-425d-9033-5bda4f776e4a" />
<img width="783" height="348" alt="image" src="https://github.com/user-attachments/assets/7f69f3c9-15d2-4495-bde7-1bd914f10574" />
<img width="1275" height="800" alt="image" src="https://github.com/user-attachments/assets/c294d84e-b6ca-4370-b42b-318869757e1c" />
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/23f2a088-1471-4dbc-b9c2-44de125b6262" />



<img width="772" height="331" alt="image" src="https://github.com/user-attachments/assets/da05e950-6a69-4089-a6f1-398c09e15538" />

<img width="1408" height="727" alt="image" src="https://github.com/user-attachments/assets/c1a1a4de-ebf1-4652-8228-4f18cec84656" />

<img width="683" height="351" alt="image" src="https://github.com/user-attachments/assets/cffd5a29-912d-4cc0-a781-4a4c3910afa2" />
# My Understanding of Indexes in Vector Databases: Flat Index, ANN, HNSW, HFresh

![ChatGPT](https://miro.medium.com/v2/1*INbacS5-opb09u_8i24ugw.png)

_ChatGPT_

While creating my RAG playlist on my YouTube “**Praveen Reddy Learnings”**, I came to a topic: **Indexing in Vector Databases**.

![](https://miro.medium.com/v2/1*ownPWGj6hyWgOdMoIO-4Mg.png)

As I started preparing for it, I realised that I had never actually wrote a blog dedicated to vector indexes, which is why I decided to write this blog.

We need to understand, **how does a Vector Database search through millions of vectors so quickly?** That’s where indexes come in. So in this blog, let’s start from the basics, understand why indexes are needed in Vector Databases, explore the different indexing techniques available, and then dive deep into the most popular one used today: **HNSW**.

## Indexes

> How does a Vector Database find the most similar vectors so quickly?

Imagine we have only 100 vectors stored in your database. When a user asks a question, the user query is first converted into an embedding, and the database can simply compare the user query vector against all 100 vectors to find the most similar matches(_using cosine similarity or so…_).

Here it is a small dataset so, it is fine but, what happens when the dataset grows? What if we have 10 Million vectors ?

For every user query, the database would need to compare the user query vector against 10 Million vectors stored in the vector DB. This approach is known as **Brute Force Search**.

> The major drawback here is: **Speed.**

As the number of vectors increases, the number of similarity calculations also increases. What works well for hundreds of vectors quickly becomes impractical when dealing with millions or even billions of vectors. The search latency starts increasing, computational costs go up, and the user experience suffers. **This is exactly the problem that indexes are designed to solve.**

Instead of checking every vector in the database, an index helps narrow down the search space and quickly guide the search toward regions where similar vectors are most likely to be found.

As we all know that, the concept of indexing is not new. We have been using indexes in traditional relational databases for decades. Imagine an `employees` table containing millions of records, and a user executes a query like:

```sql
SELECT *
FROM employees
WHERE employee_id = 1001;
```

Without an index, the database would have to scan every row in the table until it finds the matching employee. This process, known as a **full table scan**, becomes increasingly expensive as the table grows. To solve this problem, databases create indexes on frequently searched columns such as `employee_id`. Once an index is available, the database can directly navigate to the required records instead of searching through all rows, significantly reducing query execution time. Vector Databases face a very similar challenge. Instead of searching through millions of vector rows. Just as traditional databases use indexes to avoid scanning entire tables, **Vector Databases use specialised vector indexes to avoid comparing a query against every stored vector, making similarity search fast and scalable.**

Before we dive into the different types of vector indexes, below are the three key factors that every indexing algorithm is trying to optimise:

### 1. Search Speed

How quickly can the database return results?

### 2. Accuracy (Recall)

How close are the returned results to the actual nearest neighbours?

### 3. Memory Consumption

How much memory is required to store and maintain the index?

Now, let’s dive into some of the most commonly used indexing techniques in Vector Databases.

## 1. Flat Index (Brute Force)

The simplest indexing technique available in Vector Databases is the **Flat Index**, often referred to as **Brute Force Search**. Although it is called an index, it doesn’t perform any optimization. The vectors are simply stored as they are, and whenever a query arrives, the database compares the query vector against every single vector in the dataset. It calculates the similarity score for each vector, sorts the results, and returns the top matching vectors. In other words, nothing is skipped — every vector is examined before producing the final result.

## 2. Approximate Nearest Neighbour (ANN)

As datasets grew larger, researchers realised that most AI applications do not need the mathematically perfect nearest neighbour. For example, if the best match has a similarity score of **0.95** and another result scores **0.94**, the difference is often negligible from a user’s perspective. This led to the concept of **Approximate Nearest Neighbour (ANN)**, where the goal is to find results that are very close to the actual nearest neighbours while dramatically improving search speed.

### IVF (Inverted File Index)

> One of the earliest ANN techniques is **IVF (Inverted File Index)**. Instead of searching every vector, first group similar vectors into clusters and then search only within the most relevant cluster.

### **IVF Working:**

During index creation, vectors are grouped into multiple clusters, and a centroid is created for each cluster. When a query arrives, the database first finds the nearest centroid and then searches only the vectors belonging to that cluster.

![ChatGPT](https://miro.medium.com/v2/1*nGqxoPquvNV3ljtO9XUrQg.png)

_ChatGPT_

This significantly reduces the search space. Instead of comparing against one million vectors, the database may only need to examine a few thousand vectors within the selected cluster, resulting in much faster searches.

### IVF Limitations:

The main limitation of IVF is that the actual nearest neighbor may exist in a different cluster than the one selected for the search. If that cluster is never examined, the best result can be missed, reducing recall, which is being handled in the next technique HNSW.

## HNSW (Hierarchical Navigable Small World)

Now comes the most popular indexing technique used in modern Vector Databases: **HNSW (Hierarchical Navigable Small World)**. The reason for its popularity is simple — it provides an excellent balance between **search speed, recall, and scalability**. Because of this balance, HNSW has become the default indexing choice for many production-grade vector databases.

In HNSW, every vector is represented as a node, and each node is connected to a set of nearby nodes. Together, these connections form a graph. When a query arrives, instead of comparing against every vector in the dataset, the algorithm navigates through this graph, hopping from node to node until it reaches the vectors most similar to the query.

![ChatGPT](https://miro.medium.com/v2/1*hv48xW7EHJwMTMcG4mHN0g.png)

_ChatGPT_

Instead of maintaining a single graph, HNSW organises the graph into multiple layers.

- Top Layer: Very sparse, containing only a few nodes that provide a rough starting point.
- Middle Layers: More nodes and connections, helping refine the search.
- Bottom Layer: Contains almost all vectors and performs the final fine-grained search.

> _A useful analogy is navigating with maps:_You might first look at a country map to find the right region, then zoom into a state map, then a city map, and finally a street map. HNSW follows a similar approach, progressively narrowing down the search as it moves through the layers.

Because only a small portion of the graph is explored, HNSW can find highly relevant vectors without examining the entire dataset, making searches extremely efficient.

HNSW has become the industry standard because it offers an attractive combination of benefits:

- Extremely Fast Search: Only a small fraction of the dataset is explored during retrieval.
- High Recall: Often achieves recall rates above 95%, meaning it finds results very close to the true nearest neighbours.
- Excellent Scalability: Works efficiently even when the dataset contains millions of vectors.

### HNSW Parameters

### M:

The **M** parameter controls how many neighbours each node maintains in the graph.

Higher **M**

- Better graph connectivity
- Higher recall
- Increased memory usage

Lower **M**

- Lower memory consumption
- Faster index creation
- Reduced recall

### efConstruction

The **efConstruction** parameter controls how much effort HNSW spends while building the graph. During index creation, HNSW evaluates multiple candidate nodes before deciding which neighbours should be connected.

Higher efConstruction:

- Better graph quality
- Higher recall
- Longer indexing time

Lower efConstruction:

- Faster index creation
- Lower graph quality
- Potentially lower recall

### efSearch

The **efSearch** parameter is used during query time and determines how many candidate nodes are explored during the search.

Higher efSearch:

- Explores more nodes
- Better recall
- Slower search

Lower efSearch:

- Faster search
- Lower recall

A simple **efSearch** definition is:

> How much effort should the database spend looking for the best possible answer?

The higher the value, the more effort it spends and the better the chances of finding the true nearest neighbors.

### Dynamic Indexes

While HNSW works exceptionally well for large datasets, maintaining a graph structure for very small datasets may be unnecessary. To address this, some Vector Databases such as Weaviate introduced **Dynamic Indexes**.

The idea is simple:

> For small datasets, the database uses a Flat Index because brute-force search is already fast enough. As the dataset grows, it automatically switches to HNSW to maintain high search performance. This approach avoids the overhead of maintaining an HNSW graph for tiny datasets while still providing scalability when the amount of data increases.

## HFresh

While HNSW has become the most popular indexing technique, it comes with a tradeoff: _the graph structure requires additional memory_. As the number of vectors grows into the hundreds of millions or billions, maintaining a large graph can become expensive. To address this challenge, Weaviate introduced a newer indexing approach called **HFresh**.

Instead of building an HNSW graph for every vector in the dataset, HFresh first groups similar vectors into clusters. Rather than navigating through millions of individual vectors, it creates an HNSW graph only on the cluster centroids. During a search, the system first identifies the most relevant clusters and then searches within those clusters to find the final results.

This approach significantly reduces memory consumption because the graph is maintained on a much smaller set of centroids rather than on every vector. As a result, HFresh can scale more efficiently for extremely large datasets while still delivering good search performance.

For most RAG applications and medium-sized datasets, HNSW remains the most commonly used choice. However, for very large deployments where memory efficiency becomes a major concern, HFresh can be an attractive alternative.

So,

- Flat Index gives perfect accuracy but doesn’t scale.
- IVF introduced the idea of reducing the search space through clustering.
- HNSW took things further by organizing vectors into a hierarchical graph structure that allows extremely fast navigation while maintaining high recall.

That’s it all about Indexing in vector stores.


## 5. Indexes in an interview: story, problem, solution and workflow

### A. Flat index (brute-force search)

**The story**

You have a small collection of books. It is easy to inspect every book to find the best match. You do not need a complicated catalogue.

**Problem**

For a large collection, comparing the query against every vector takes more time and compute.

**Solution**

Use a flat index when the collection is small enough that scanning all vectors is acceptable, or when exact nearest-neighbour results are important.

**How it works — step by step**

1. Store the vectors.
2. Convert the incoming query into a query vector.
3. Calculate the selected similarity or distance between the query and every stored vector.
4. Rank all vectors by score or distance.
5. Return the top-k results.

**Purpose and use cases**

- Exact nearest-neighbour search.
- Small datasets.
- Baseline for measuring ANN recall and quality.

**Useful when**

- The dataset is small.
- Exact results matter more than search speed.
- A simple baseline is needed.

**When not to use**

- The dataset is very large and latency is critical.
- Scanning every vector is too expensive for the workload.

**Easy memory trick**

**Flat = check everything.** Simple and exact, but potentially slow at scale.

**Interview-ready summary**

“A flat index performs brute-force nearest-neighbour search. It compares the query vector with every stored vector and returns the top matches. It is simple and provides exact results, but search cost grows with the dataset size, so it may not scale for very large collections.”

### B. IVF (Inverted File Index)

**The story**

Instead of searching every book in a huge library, first divide the books into subject sections. When a visitor asks a question, identify the most relevant sections and search within those sections.

**Problem**

Flat search examines every vector. At large scale, this can create high search latency and computational cost.

**Solution**

IVF groups vectors into clusters. At query time, it selects the closest cluster centroids and searches the vectors in the selected clusters rather than the entire collection.

**How it works — step by step**

1. **Training / clustering:** Use a clustering method such as k-means to divide the dataset into groups.
2. **Create centroids:** Calculate a centroid for each cluster.
3. **Assign vectors:** Associate each stored vector with its cluster.
4. **Receive a query:** Convert the user's query into an embedding.
5. **Find nearby centroids:** Compare the query vector with the centroids.
6. **Probe selected clusters:** Search only the selected clusters.
7. **Rank candidates:** Calculate distances or similarities for the candidate vectors.
8. **Return top-k:** Return the best matches found in the searched clusters.

**Key term — `nlist` and `nprobe`**

- `nlist`: Number of clusters (inverted lists) created for the index.
- `nprobe`: Number of clusters searched for a query.

A higher `nprobe` searches more clusters. This can improve recall, but it also increases query work and latency.

**Purpose and use cases**

- Reduce the number of vectors examined during search.
- Support large datasets where a full scan is too costly.
- Workloads where a speed/recall trade-off is acceptable.

**Useful when**

- The collection is large.
- Clustering provides useful groups.
- You need to control how much of the dataset is searched.

**When not to use**

- The dataset is tiny and a flat scan is already fast.
- The workload needs exact nearest neighbours.
- Cluster selection risks missing relevant vectors and the required recall cannot tolerate that trade-off.

**Easy memory trick**

**IVF = divide into clusters, then search selected clusters.**

**Interview-ready summary**

“IVF is an ANN index that partitions vectors into clusters represented by centroids. At query time, it finds the closest centroids and searches only a selected number of clusters. This reduces the search space. The `nprobe` parameter controls how many clusters are searched: increasing it can improve recall but usually increases latency.”

### C. HNSW (Hierarchical Navigable Small World)

**The story**

Imagine navigating a city using maps at different zoom levels. First use a country-level map to find the broad region, then a state map, then a city map, and finally local streets. You move through connected locations rather than checking every address.

**Problem**

Flat search scans all vectors. IVF relies on cluster selection, and the true nearest neighbour may be in a cluster that was not selected.

**Solution**

HNSW creates a multi-layer graph. Vectors are represented as nodes connected to nearby nodes. Search navigates through the graph, starting at a sparse upper layer and refining the search in denser lower layers.

**How it works — step by step**

1. **Represent vectors as nodes:** Each vector is a node in the graph.
2. **Connect neighbours:** Nodes are connected to selected nearby nodes.
3. **Build hierarchical layers:** Upper layers contain fewer nodes; lower layers contain more nodes.
4. **Start at an upper layer:** Begin from an entry point in the sparse top layer.
5. **Navigate toward a closer node:** Compare the query with connected candidates and move toward nodes that are closer to the query.
6. **Descend layers:** Use the result as a starting point in the next, denser layer.
7. **Search the bottom layer:** Explore candidates more thoroughly to identify strong nearest-neighbour matches.
8. **Return top-k:** Return the best candidates found.

**HNSW parameters**

| Parameter | What it controls | Increasing it generally means |
|---|---|---|
| `M` | Maximum/target graph connections per node, as implemented by the library | More connectivity and memory use; can improve recall |
| `efConstruction` | Candidate-search effort while building the graph | More build time and memory/work during construction; can improve graph quality |
| `efSearch` | Candidate-search effort at query time | More search work and latency; can improve recall |

**Remember the difference**

- `M` = graph connectivity.
- `efConstruction` = effort when building the graph.
- `efSearch` = effort when searching the graph.

Exact parameter behavior and limits can vary by library or vector database, so check the implementation's documentation when tuning.

**Purpose and use cases**

- Fast approximate nearest-neighbour search.
- Low-latency similarity search.
- Large vector collections where high recall is important.
- Common retrieval workloads in RAG systems.

**Useful when**

- You need a strong speed/recall balance.
- Low query latency is important.
- You can accommodate the memory overhead of the graph.

**When not to use**

- Memory is extremely constrained.
- The dataset is so small that a flat scan is simpler and fast enough.
- Exact nearest-neighbour results are mandatory.
- The graph's build and maintenance overhead is not justified by the workload.

**Easy memory trick**

**HNSW = connected graph + multiple levels.** Start broad, move closer, refine at the bottom.

**Interview-ready summary**

“HNSW is a graph-based ANN index. Each vector is represented as a node connected to nearby nodes, and the graph is organized into hierarchical layers. Search starts at a sparse upper layer, navigates toward closer nodes, and descends to denser layers for refinement. `M` controls graph connectivity, `efConstruction` controls graph-building effort, and `efSearch` controls query-time exploration. HNSW offers a strong speed/recall balance but uses additional memory for its graph.”

### D. HFresh (as described in the source notes)

**The story**

Imagine a huge city with millions of houses. Rather than building a navigation graph connecting every house, create a graph connecting neighbourhood centres. First navigate to promising neighbourhoods, then search within those neighbourhoods.

**Problem**

HNSW maintains graph connections for individual vectors. At very large scale, this graph structure can require substantial memory.

**Solution**

The source describes HFresh as grouping similar vectors into clusters and building an HNSW graph over the cluster centroids rather than over every individual vector.

**How it works — step by step**

1. Group similar vectors into clusters.
2. Calculate a centroid for each cluster.
3. Build an HNSW graph over the centroids.
4. Receive a query vector.
5. Navigate the centroid graph to identify relevant clusters.
6. Search within those clusters for individual vectors.
7. Return the best matching vectors found.

**Purpose and use cases**

- Reduce the memory needed for a graph over a very large vector collection.
- Explore a cluster-first approach while retaining graph navigation over centroids.

**Useful when**

- The deployment is extremely large.
- HNSW graph memory is a significant concern.
- The implementation's recall and latency meet the workload's requirements.

**When not to use**

- The dataset is small or medium-sized and ordinary HNSW is sufficient.
- You require a well-understood, widely supported index and have not validated the implementation.
- The additional clustering and search stages do not meet latency or recall requirements.

**Easy memory trick**

**HFresh = HNSW over cluster centres, not every vector** (as described in the supplied article).

**Interview-ready summary**

“The supplied article describes HFresh as a memory-conscious approach for very large vector collections. It clusters vectors and maintains an HNSW graph over cluster centroids. Search first identifies relevant clusters through the centroid graph and then searches within those clusters. The goal is to reduce graph memory compared with maintaining graph connections for every vector.”

> **Source boundary:** The HFresh explanation above follows the supplied article. Validate its availability, exact algorithm, configuration, and production status against the particular vector database's current documentation before presenting it as a general industry-standard index.

## 6. Quick comparison: Flat vs IVF vs HNSW vs HFresh

| Index | Main idea | Search behaviour | Main advantage | Main trade-off |
|---|---|---|---|---|
| Flat | Store vectors without search-space pruning | Compare against every vector | Exact results and simplicity | Search work grows with dataset size |
| IVF | Cluster vectors and search selected clusters | Probe selected inverted lists | Reduces search space | May miss neighbours in unsearched clusters |
| HNSW | Hierarchical graph of vector nodes | Navigate graph from upper to lower layers | Strong speed/recall balance | Graph memory overhead |
| HFresh | Graph over cluster centroids, per supplied article | Navigate centroids, then search selected clusters | Reduced graph memory goal | Validate implementation and recall/latency trade-offs |

## 7. Choosing an index: practical decision story

Ask these questions in order:

1. **Is the dataset small, and is exact search important?** Start by considering Flat.
2. **Is the dataset large, and can the data be usefully clustered?** Evaluate IVF.
3. **Do you need fast search with high recall and have enough memory?** Evaluate HNSW.
4. **Is graph memory a major concern at extremely large scale?** Investigate the centroid-graph approach described as HFresh, and verify support in your chosen database.

Do not choose an index only because it is popular. Benchmark it with representative queries and your actual embeddings, data distribution, latency target, recall target, update pattern, and memory budget.

## 8. Easy overall memory trick

- **Flat:** Scan everything.
- **IVF:** Cluster first, search selected clusters.
- **HNSW:** Navigate a multi-layer graph.
- **HFresh:** Navigate a graph of cluster centres, then search within clusters.
- **ANN:** Search faster by examining a subset of the full search space, accepting a possible recall trade-off.

## 9. Interview questions and answers

### Q1. Why do vector databases need indexes?

**Answer:** Vector databases need indexes to retrieve similar vectors efficiently as collections grow. Without an index, the database may compare a query vector with every stored vector. Indexes reduce the search space and improve retrieval speed.

### Q2. What is a flat index?

**Answer:** A flat index performs brute-force search. It compares the query vector with every stored vector and returns the top matches. It is simple and exact, but can be slow for very large datasets.

### Q3. What is ANN?

**Answer:** ANN stands for Approximate Nearest Neighbour. It aims to find vectors that are very close to the true nearest neighbours while searching fewer candidates. It improves speed, but may sacrifice some recall.

### Q4. Is ANN an index like HNSW?

**Answer:** ANN is a search approach or category, whereas HNSW and IVF are specific indexing techniques that can perform approximate nearest-neighbour search.

### Q5. How does IVF work?

**Answer:** IVF partitions vectors into clusters and creates a centroid for each cluster. At query time, it finds nearby centroids and searches only a selected number of clusters, reducing the number of vectors examined.

### Q6. What is the difference between `nlist` and `nprobe`?

**Answer:** `nlist` is the number of clusters created in the IVF index. `nprobe` is the number of clusters searched for a query. Increasing `nprobe` generally improves recall while increasing search work and latency.

### Q7. What is the main limitation of IVF?

**Answer:** The true nearest neighbour may be in a cluster that was not selected. If that cluster is not searched, the result can be missed and recall can decrease.

### Q8. How does HNSW work?

**Answer:** HNSW represents vectors as nodes in a graph, with connections to nearby nodes. It organizes the graph into multiple layers. Search starts in a sparse upper layer and navigates toward closer nodes before refining the search in denser lower layers.

### Q9. What does HNSW stand for?

**Answer:** Hierarchical Navigable Small World.

### Q10. What is the role of `M` in HNSW?

**Answer:** `M` controls graph connectivity by determining how many neighbour connections nodes maintain. Higher connectivity can improve recall but increases memory consumption.

### Q11. What is the difference between `efConstruction` and `efSearch`?

**Answer:** `efConstruction` controls the effort used to build the HNSW graph. `efSearch` controls the effort used to explore candidates during query-time search. Increasing either can improve quality in its respective phase, but increases computational work.

### Q12. Why is HNSW popular?

**Answer:** HNSW provides a strong balance of search speed, recall, and scalability. It can find highly relevant vectors without examining the entire dataset, although it requires additional memory for the graph.

### Q13. IVF vs HNSW — what is the difference?

**Answer:** IVF uses clustering and searches selected clusters. HNSW uses graph navigation across hierarchical layers. IVF controls search through the number of clusters probed, while HNSW controls graph construction and query exploration through parameters such as `M`, `efConstruction`, and `efSearch`.

### Q14. What is HFresh, according to the supplied article?

**Answer:** The article describes HFresh as clustering vectors and building an HNSW graph over cluster centroids rather than every vector. The goal is to reduce graph memory for extremely large collections. Its exact implementation and availability should be checked against the relevant database documentation.

### Q15. Which index would you choose for a production RAG application?

**Answer:** I would not select an index based on the RAG label alone. I would evaluate the number of chunks, query latency target, required recall, memory budget, ingestion/update pattern, and the vector database's supported indexes. I would benchmark Flat as an exact baseline, then compare IVF and HNSW using representative queries. I would investigate other approaches if memory becomes a limiting factor.

### Q16. How do you evaluate an ANN index?

**Answer:** Compare its retrieved top-k results with exact-search results to measure recall, and measure query latency and memory consumption. Also test index-build time and update behaviour when those matter to the application.

### Q17. If you increase `efSearch`, what happens?

**Answer:** HNSW explores more candidates during query-time search. This generally improves the chance of finding true nearest neighbours, but increases search work and latency.

### Q18. If you increase `nprobe` in IVF, what happens?

**Answer:** IVF searches more clusters. This can improve recall because more of the vector space is examined, but it generally increases query work and latency.

### Q19. Why might Flat be useful even when production uses ANN?

**Answer:** Flat provides an exact-search baseline. Its results can be compared with ANN results to measure recall and understand the quality lost in exchange for faster retrieval.

### Q20. What are the three main trade-offs when selecting a vector index?

**Answer:** Search speed, recall/accuracy, and memory consumption. Index build time and update behaviour can also matter in production.

## 10. One-minute interview story

“When we build a RAG application, we convert document chunks into embeddings and store them in a vector database. When a user asks a question, we embed the query and retrieve the most similar chunks.

If we have only a small number of vectors, a Flat index can compare the query against every vector and return exact nearest neighbours. But as the collection grows to millions of vectors, brute-force search becomes expensive.

To reduce the search space, IVF groups vectors into clusters and searches only selected clusters. HNSW takes a different approach: it builds a multi-layer graph and navigates through connected vector nodes to find relevant candidates quickly. HNSW parameters such as `M`, `efConstruction`, and `efSearch` let us tune graph connectivity, build effort, and query-time effort.

The trade-off is always among latency, recall, and memory. In production, I would benchmark the available indexes using real queries and choose based on the application's recall, latency, memory, and ingestion requirements.”

---





<img width="772" height="331" alt="image" src="https://github.com/user-attachments/assets/da05e950-6a69-4089-a6f1-398c09e15538" />

<img width="1408" height="727" alt="image" src="https://github.com/user-attachments/assets/c1a1a4de-ebf1-4652-8228-4f18cec84656" />

<img width="683" height="351" alt="image" src="https://github.com/user-attachments/assets/cffd5a29-912d-4cc0-a781-4a4c3910afa2" />
