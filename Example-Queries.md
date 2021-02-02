### 1. Find genes or gene products active within the nucleus.

```json
{
  "message": {
    "query_graph": {
      "nodes": {
        "n0": {
          "category": "biolink:GeneOrGeneProduct"
        },
        "n1": {
          "category": "biolink:AnatomicalEntity",
          "id": "GO:0005634"
        }
      },
      "edges": {
        "e0": {
          "subject": "n0",
          "object": "n1",
          "predicate": "biolink:part_of"
        }
      }
    }
  }
}
```