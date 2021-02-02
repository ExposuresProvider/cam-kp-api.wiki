### 1. Find genes or gene products present in the nucleus.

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

### 2. Find molecular activities occurring within the cytoplasm.

```json
{
  "message": {
    "query_graph": {
      "nodes": {
        "n0": {
          "category": "biolink:BiologicalProcessOrActivity"
        },
        "n1": {
          "category": "biolink:AnatomicalEntity",
          "id": "GO:0005737"
        }
      },
      "edges": {
        "e0": {
          "subject": "n0",
          "object": "n1",
          "predicate": "biolink:occurs_in"
        }
      }
    }
  }
}
```