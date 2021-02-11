### 1. Find genes or gene products present in the nucleus (GO:0005634).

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

### 2. Find molecular activities occurring within the cytoplasm (GO:0005737).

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

### 3. Find genes causally upstream of the activity of ‘GPR35’, specifically occurring within leukocytes (CL:0000738).

```json
{
  "message": {
    "query_graph": {
      "nodes": {
        "n0": {
          "category": "biolink:GeneOrGeneProduct"
        },
        "n1": {
          "category": "biolink:GeneOrGeneProduct",
          "id": "UniProtKB:Q9HC97"
        },
        "n2": {
          "category": "biolink:AnatomicalEntity",
          "id": "CL:0000738"
        }
      },
      "edges": {
        "e0": {
          "subject": "n0",
          "object": "n1",
          "predicate": "biolink:affects_activity_of"
        },
        "e1": {
          "subject": "n1",
          "object": "n2",
          "predicate": "biolink:part_of"
        }
      }
    }
  }
}
```