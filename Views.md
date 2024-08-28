# Graph views

## Reverse

## Subgraph

## Undirect

## Reference and owning views

When writing generic code, `graph_ref_view` and `graph_owning_view` are used to manage the ownership of graphs:

  - `graph_ref_view`: Creates a non-owning reference to a graph, allowing you to operate on the graph without extending its lifetime.
  - `graph_owning_view`: Wraps a graph and takes ownership of it, ensuring the graph is kept alive for the duration of the view's use.

In practice, you should use the function `views::graph_all` to wrap a graph to either `graph_ref_view` or `graph_owning_view` depending on its type.
This mecanism is used to manage the ownership of graphs under the hood, allowing to safely manipulate views like :

```cpp
static_digraph graph = ...;
vertex_t<static_digraph> s = ...; 

for(auto && [u, dist] : dijkstra(views::reverse(graph), length_map, s)) {
    ...;
}
```

# Mapping views

## Reference and owning views

`mapping_ref_view`, `mapping_owning_view` and `mapping_all` provide essentially the same mechanism that `graph_ref_view` etc... for mappings.

Additionally, `mapping_ref_view` and `mapping_owning_view` allow to wrap a lambda into a viable mapping, i.e. provide the `operator[]` for calling it :

```cpp
for(auto && [u, dist] : dijkstra(graph, [](auto && a) { return 1; }, s)) {
    ...;
}
```

# Utility views

