# Colab quick start

Open colab.research.google.com in the phone's browser, create a notebook, and paste each cell into its own code cell. CPU is enough for everything here; a GPU runtime (Runtime, Change runtime type) only helps with bigger graphs.

## Cell 1: install and check versions

The reviewed release is torch-geometric 2.8.0.post1, which needs PyTorch 2.9 or newer (Colab ships PyTorch preinstalled).

```python
import torch
print("torch", torch.__version__, "cuda", torch.version.cuda)
major, minor = (int(p) for p in torch.__version__.split("+")[0].split(".")[:2])
if (major, minor) < (2, 9):
    print("This PyTorch is older than 2.9: PyG 2.8 will not support it. Tell me this version.")
```

```python
%pip -q install torch-geometric==2.8.0.post1
import torch_geometric
print("torch_geometric", torch_geometric.__version__)
```

Basic layers need no extensions. Neighbour sampling (`NeighborLoader`, `LinkNeighborLoader`) needs `pyg-lib` or `torch-sparse`, and k-NN graph building needs `pyg-lib`. Extension wheels must match the exact Python, PyTorch and CUDA or CPU build; never install a wheel built for a different PyTorch release just because the import works. `torch-cluster` and `torch-spline-conv` are deprecated and ignored in 2.8. To find the matching wheel page:

```python
base = torch.__version__.split("+")[0]
variant = "cpu" if torch.version.cuda is None else "cu" + torch.version.cuda.replace(".", "")
print(f"https://data.pyg.org/whl/torch-{base}+{variant}.html")
# Open the printed page; if it lists a pyg-lib wheel for this Python version, install it with:
# %pip -q install --only-binary=:all: pyg-lib -f <that page>
# The page may only exist for the x.y.0 release (e.g. torch-2.14.0+cpu for torch 2.14.1).
```

## Cell 2: structural checks on a tiny graph

```python
import torch
from torch_geometric.data import Data, Batch
from torch_geometric.utils import to_undirected, is_undirected, contains_self_loops

pairs = torch.tensor([[0, 1], [1, 2]])              # rows of (source, target)
edge_index = to_undirected(pairs.t().contiguous(), num_nodes=4)   # [2, num_edges], both directions
g = Data(x=torch.randn(4, 3), edge_index=edge_index)              # node 3 has no edges (isolated)
g.validate(raise_on_error=True)
assert edge_index.dtype == torch.long and edge_index.size(0) == 2
assert g.num_nodes == 4 and is_undirected(g.edge_index) and not contains_self_loops(g.edge_index)

empty = Data(x=torch.randn(2, 3), edge_index=torch.empty(2, 0, dtype=torch.long))
empty.validate(raise_on_error=True)

b = Batch.from_data_list([g, empty, g])
print(b)            # 10 nodes in one disconnected graph
print(b.batch)      # graph index for each node
print(b.edge_index) # edges of the third graph are shifted by 6 (= 4 + 2 nodes before it)
```

## Cell 3: node classification on Cora (validation-selected, several seeds, baseline)

```python
import copy, statistics
import torch
import torch.nn.functional as F
from torch_geometric.datasets import Planetoid
from torch_geometric.nn import GCNConv

dataset = Planetoid(root="/content/data/Cora", name="Cora", split="public")
data = dataset[0]
data.validate(raise_on_error=True)
print(data)   # expected: 2,708 nodes, 10,556 directed edge entries, 1,433 features, 7 classes
print("train/val/test nodes:", int(data.train_mask.sum()), int(data.val_mask.sum()), int(data.test_mask.sum()))

class GCN(torch.nn.Module):
    def __init__(self, in_ch, hid, out_ch):
        super().__init__()
        self.conv1, self.conv2 = GCNConv(in_ch, hid), GCNConv(hid, out_ch)
    def forward(self, x, edge_index):
        x = self.conv1(x, edge_index).relu()
        x = F.dropout(x, p=0.5, training=self.training)
        return self.conv2(x, edge_index)

class MLP(torch.nn.Module):           # baseline that ignores the edges
    def __init__(self, in_ch, hid, out_ch):
        super().__init__()
        self.lin1, self.lin2 = torch.nn.Linear(in_ch, hid), torch.nn.Linear(hid, out_ch)
    def forward(self, x, edge_index):
        x = self.lin1(x).relu()
        x = F.dropout(x, p=0.5, training=self.training)
        return self.lin2(x)

def run(model_cls, seed, epochs=200):
    torch.manual_seed(seed)
    model = model_cls(dataset.num_features, 64, dataset.num_classes)
    opt = torch.optim.Adam(model.parameters(), lr=0.01, weight_decay=5e-4)
    def acc(mask):
        model.eval()
        with torch.no_grad():
            pred = model(data.x, data.edge_index).argmax(dim=1)
        return (pred[mask] == data.y[mask]).float().mean().item()
    best_val, best_state = -1.0, None
    for _ in range(epochs):
        model.train(); opt.zero_grad()
        out = model(data.x, data.edge_index)
        F.cross_entropy(out[data.train_mask], data.y[data.train_mask]).backward()
        opt.step()
        val = acc(data.val_mask)
        if val > best_val:                       # select on validation only
            best_val, best_state = val, copy.deepcopy(model.state_dict())
    model.load_state_dict(best_state)
    return best_val, acc(data.test_mask)         # test evaluated once, after selection

for name, cls in [("GCN", GCN), ("MLP baseline", MLP)]:
    results = [run(cls, s) for s in range(5)]
    tests = [t for _, t in results]
    print(f"{name}: test per seed {[round(t, 3) for t in tests]}, "
          f"mean {statistics.mean(tests):.3f}, sd {statistics.stdev(tests):.3f}")
```

Cora's public masks define a transductive task: all nodes and edges are visible during training, only labels are hidden.

## Cell 4: graph classification on ENZYMES

```python
import copy
import torch
import torch.nn.functional as F
from torch_geometric.datasets import TUDataset
from torch_geometric.loader import DataLoader
from torch_geometric.nn import GCNConv, global_mean_pool

dataset = TUDataset(root="/content/data/TU", name="ENZYMES")
print(dataset, dataset.num_features, dataset.num_classes)   # 600 graphs, 3 node-label features, 6 classes

perm = torch.randperm(len(dataset), generator=torch.Generator().manual_seed(0))
n_train, n_val = int(0.8 * len(dataset)), int(0.1 * len(dataset))
train_ds = dataset[perm[:n_train]]
val_ds = dataset[perm[n_train:n_train + n_val]]
test_ds = dataset[perm[n_train + n_val:]]
train_loader = DataLoader(train_ds, batch_size=32, shuffle=True)
val_loader, test_loader = DataLoader(val_ds, batch_size=64), DataLoader(test_ds, batch_size=64)

class GraphClassifier(torch.nn.Module):
    def __init__(self, in_ch, hid, out_ch):
        super().__init__()
        self.conv1, self.conv2 = GCNConv(in_ch, hid), GCNConv(hid, hid)
        self.lin = torch.nn.Linear(hid, out_ch)
    def forward(self, x, edge_index, batch):
        x = self.conv1(x, edge_index).relu()
        x = self.conv2(x, edge_index).relu()
        return self.lin(global_mean_pool(x, batch))    # [num_graphs_in_batch, out_ch]

torch.manual_seed(0)
model = GraphClassifier(dataset.num_features, 64, dataset.num_classes)
opt = torch.optim.Adam(model.parameters(), lr=0.01)

@torch.no_grad()
def accuracy(loader):
    model.eval(); correct = total = 0
    for batch in loader:
        pred = model(batch.x, batch.edge_index, batch.batch).argmax(dim=1)
        correct += int((pred == batch.y.view(-1)).sum()); total += batch.num_graphs
    return correct / total

best_val, best_state = -1.0, None
for epoch in range(100):
    model.train()
    for batch in train_loader:
        opt.zero_grad()
        out = model(batch.x, batch.edge_index, batch.batch)
        F.cross_entropy(out, batch.y.view(-1).long()).backward()
        opt.step()
    val = accuracy(val_loader)
    if val > best_val:
        best_val, best_state = val, copy.deepcopy(model.state_dict())
model.load_state_dict(best_state)
print(f"best val {best_val:.3f}, test {accuracy(test_loader):.3f} (60 test graphs: expect wide uncertainty)")
```

A random split is acceptable for this teaching example; for molecules use a scaffold split, and for patients, sites or time use grouped or time-based splits. Repeat with several seeds before comparing models.

## Reading results

- Compare against the baseline and across seeds; a difference smaller than the seed spread is not evidence.
- Small test sets give wide uncertainty; say how many test nodes, graphs or edges were used.
- Short runs on random labels only test the mechanics; they show no learned signal.
