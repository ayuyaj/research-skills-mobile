---
name: kdense-torch-geometric
description: Supports building and checking graph neural networks with PyTorch Geometric (PyG) in Google Colab, covering graph data objects and edge_index, node, link and graph classification, message passing layers (GCN, GAT, GraphSAGE, GIN), heterogeneous graphs, neighbor sampling, custom datasets from tables, and explanations. Use when a student works with torch_geometric code or wants to learn from data shaped as a network (molecules, citations, social or biological networks), needs a split and evaluation plan that avoids leakage, or wants errors and results they paste or screenshot explained; not for general network statistics with NetworkX or for non-graph PyTorch models.
license: MIT
---

# Graph Neural Networks with PyTorch Geometric

Helps a student build graph neural networks (GNNs): models that learn from data shaped as a network of nodes (things such as atoms, papers or people) joined by edges (bonds, citations, friendships). PyTorch Geometric (PyG) is the standard PyTorch library for this. Claude explains the ideas, writes Colab cells, checks graph construction and data splits, and helps judge whether results are real.

## What to give me

- The task: predict something about nodes (node classification), about missing or future edges (link prediction), or about whole graphs (graph classification or regression).
- The data: a standard dataset name (e.g. Cora, ENZYMES) or a description of your tables (node table with IDs and features, edge table with source and target IDs, labels).
- Any code, error messages, `print(data)` output, training logs or plots (paste text or send a screenshot).

Ask for missing details one at a time, starting with the task level (node, edge or graph), because it decides the split, the model output and the metric.

## How to work

Explain the reasoning behind each step so the student learns the method, and let the student make the key choices (the task framing, the split unit, the model, the metric, what counts as success). Code runs in Google Colab (free, in the phone's browser); setup and complete examples are in [references/colab_quickstart.md](references/colab_quickstart.md). If a code tool is available in this chat it may be used for small checks, but never claim accuracies, AUCs or explanations that were not actually produced. A model that trains without errors has passed a mechanics check, not shown that it generalizes.

### Workflow

1. **Frame the task and the split first.** Choose the split unit before fitting features or choosing models: random graph-level splits can leak near-copies (related molecules, patients, scaffolds, time periods, sites). Node-label masks on one graph define a transductive task (all nodes visible during training) unless unseen nodes and edges are excluded. Use official splits for benchmarks (OGB uses its own `ogb` package and evaluators; never replace an official split with a random one).
2. **Build the graph and check it** (rules below). Run `data.validate(raise_on_error=True)` and the structural checks cell, including an isolated-node and an empty-edge case.
3. **Pick the layer** from the table below, checking its signature.
4. **Train with a validation set** for model and checkpoint selection; evaluate the test set once, at the end.
5. **Report honestly:** split unit, class balance, negative-edge universe for link prediction, several seeds, and a task-appropriate baseline (e.g. a model that ignores edges).

### Building graph data correctly

- A graph is a `Data` object: `x` node features `[num_nodes, num_node_features]`, `edge_index` `[2, num_edges]` of type `torch.long` (row 0 = source nodes, row 1 = target nodes), optional `edge_attr` `[num_edges, num_edge_features]`, `y` labels (node-level `[num_nodes, *]` or graph-level `[1, *]`), `pos` coordinates for spatial data.
- `edge_index` is **not** a list of pairs. If edges are rows `[[src, dst], ...]`, use `pairs.t().contiguous()`.
- Undirected graphs need both directions (edge 0–1 needs `[0,1]` and `[1,0]`), or `T.ToUndirected()`. Do not make directed or temporal relations undirected without a scientific reason.
- With no node features, set `data.num_nodes` from the node table. Inferring it from `edge_index.max() + 1` misses isolated nodes and can corrupt batching offsets and outputs.
- Keep the original ID-to-row mapping and test it separately: `validate()` checks structure but cannot see a feature row attached to the wrong entity.
- Transforms: `NormalizeFeatures` (shift by minimum, then divide by row sum), `ToUndirected` (may merge duplicate edge attributes, summing by default: check weight and label meaning), `AddSelfLoops` (can duplicate existing loops), `KNNGraph(k)` (needs `pyg-lib`), `RandomJitter`, `Compose`. A `pre_transform` runs once and is saved; a `transform` runs on every access.

### Choosing a layer

| Layer | Best for | Key idea |
|---|---|---|
| `GCNConv` | Homogeneous, semi-supervised node classification | Degree-normalized averaging of neighbours |
| `GATConv` / `GATv2Conv` | Neighbour importance varies | Attention-weighted messages |
| `SAGEConv` | Large graphs, new unseen nodes (inductive) | Sampling-friendly, learnable aggregation |
| `GINConv` | Graph classification, maximum expressiveness | Can match the 1-WL graph test under its injectivity assumptions |
| `TransformerConv` | Rich edge features | Multi-head attention with edge features |
| `EdgeConv` | Point clouds, dynamic graphs | MLP on `(x_i, x_j - x_i)` |
| `RGCNConv` | Many relation types | Relation-specific weights; needs `edge_type` IDs |
| `HGTConv` | Heterogeneous graphs | Type-specific attention; takes dictionaries |

- `GCNConv` accepts a scalar `edge_weight`, not arbitrary `edge_attr`.
- `GCNConv`, `SAGEConv` and attention layers return embeddings: add the nonlinearities (e.g. `.relu()`) between them. `GINConv` and `EdgeConv` use networks you supply that may already contain activations.
- Lazy sizes: `-1` (or `(-1, -1)` for two node types) lets PyG infer input sizes; run one forward pass under `torch.no_grad()` before creating the optimizer.
- Ready-made models: `GraphSAGE`, `GCN`, `GAT`, `GIN` in `torch_geometric.nn`.
- Custom layers subclass `MessagePassing`: `propagate()` runs `message()` (what flows along each edge), aggregation (sum, mean or max) and `update()`. Any tensor passed to `propagate` is available in `message` as `name_j` (source or neighbour) and `name_i` (target or centre). See [references/message_passing_and_datasets.md](references/message_passing_and_datasets.md).

### Task patterns

- **Node classification** (one graph): loss on `data.train_mask` nodes, choose the checkpoint on `val_mask`, test once on `test_mask`.
- **Graph classification** (many graphs): `torch_geometric.loader.DataLoader` stacks graphs as one big disconnected graph (block-diagonal, no dense matrix); `batch` maps each node to its graph; pool with `global_mean_pool`, `global_max_pool` or `global_add_pool`, never by manual reshaping. Loss: `F.cross_entropy(out, data.y.view(-1).long())`.
- **Link prediction**: split edges with `RandomLinkSplit` (`disjoint_train_ratio` keeps supervision edges out of training messages), encode nodes with a GNN, score candidate edges (e.g. dot product), train with binary cross-entropy. Message edges differ by split and negatives are sampled "absent" edges, not proven negatives; read [references/link_prediction.md](references/link_prediction.md) before trusting any AUC.
- **Heterogeneous graphs** (several node and edge types): `HeteroData`, then `to_hetero()`, `HeteroConv` or `HGTConv`. See [references/heterogeneous_and_explain.md](references/heterogeneous_and_explain.md).
- **Large graphs**: `NeighborLoader` (needs `pyg-lib` or `torch-sparse`). Only the first `batch.batch_size` nodes are seed nodes: slice outputs and labels to them; `len(num_neighbors)` should equal the number of GNN layers; `batch.n_id` maps back to original IDs. See [references/scaling.md](references/scaling.md).
- **Your own data**: build `Data` objects directly, or `InMemoryDataset` (fits in memory) or `Dataset` (on disk); from CSV tables with explicit ID mappings; from NetworkX (`from_networkx`) or SciPy sparse matrices. See [references/message_passing_and_datasets.md](references/message_passing_and_datasets.md).
- **Explanations**: `torch_geometric.explain.Explainer` with GNNExplainer, PGExplainer, CaptumExplainer or AttentionExplainer. Masks describe the model under a chosen perturbation, not causes or mechanisms.

### Common pitfalls (check these in every code review)

1. `edge_index` shaped `[num_edges, 2]` instead of `[2, num_edges]`, or not `torch.long`.
2. Missing nonlinearities between layers, or doubled ones inside a supplied MLP.
3. `add_self_loops=True` in a layer joining two different node types; use skip connections (`conv(x, edge_index) + lin(x)`).
4. NeighborLoader loss computed on all sampled nodes instead of the first `batch.batch_size`.
5. Undirected graph stored in one direction only.
6. Lazy modules not initialized before the optimizer is created.
7. Graph-level outputs made by reshaping instead of global pooling.
8. `len(num_neighbors)` not equal to the number of GNN layers.
9. Test data used for checkpoint selection, or a split that leaks related graphs, nodes or edges.

Version notes, what was verified by execution and dataset download sources are in [references/verification_notes.md](references/verification_notes.md).

## Output

For code: complete Colab cells (install and version check, data loading and structural checks, model, training with validation-based selection, one final test evaluation, several seeds, baseline).

For a plan or results:

```markdown
## Graph learning record
Task level (node / edge / graph) | Dataset and version | Nodes, edges, features, classes (from print(data))
Directed or undirected | Self-loops | Isolated nodes | Split unit and method (official / random / scaffold / time)
Model (layers, hidden size, pooling or decoder) | Baseline | Seeds
## Results
Per seed: validation metric used for selection, test metric (evaluated once)
Across seeds: mean and spread; baseline result
Link prediction only: message edges per split, negative sampling scheme, class balance of labels
## Interpretation and next step
```

## Limits of the phone version

The original's local installation (uv, pinned Torch builds, platform-specific extension wheels) becomes Colab install cells; Colab's preinstalled PyTorch version decides which PyG and extension wheels fit, so the first cell checks versions. Multi-GPU (DDP), Lightning multi-device training and very large downloads (OGB_MAG, ShapeNet, ModelNet40) do not fit free Colab and are kept as explanations only.
