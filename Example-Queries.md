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

**Curl command for the query above:**

```
curl -X POST "https://stars-app.renci.org/cam-kp/query?limit=1" -H  "accept: application/json" -H  "Content-Type: application/json" -d "{\"message\":{\"query_graph\":{\"nodes\":{\"n0\":{\"category\":\"biolink:GeneOrGeneProduct\"},\"n1\":{\"category\":\"biolink:AnatomicalEntity\",\"id\":\"GO:0005634\"}},\"edges\":{\"e0\":{\"subject\":\"n0\",\"object\":\"n1\",\"predicate\":\"biolink:part_of\"}}}}}"
```

The 'limit' parameter above is an optional parameter that is not a part of the current TRAPI standards.

The response should be similar to:

```json
{
  "message": {
    "query_graph": {
      "nodes": {
        "n0": {
          "category": "biolink:GeneOrGeneProduct"
        },
        "n1": {
          "id": "GO:0005634",
          "category": "biolink:AnatomicalEntity"
        }
      },
      "edges": {
        "e0": {
          "predicate": [
            "biolink:part_of"
          ],
          "subject": "n0",
          "object": "n1"
        }
      }
    },
    "knowledge_graph": {
      "nodes": {
        "UniProtKB:P52952": {
          "name": "NKX2-5 Hsap",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:MolecularEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:Protein"
          ]
        },
        "UniProtKB:P29474": {
          "name": "NOS3 Hsap",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:MolecularEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:Protein"
          ]
        },
        "UniProtKB:P01160": {
          "name": "NPPA Hsap",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:MolecularEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:Protein"
          ]
        },
        "GO:0003180": {
          "name": "aortic valve morphogenesis",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:BiologicalProcess"
          ]
        },
        "NCBIGENE:4846": {
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:MolecularEntity",
            "biolink:GenomicEntity",
            "biolink:Gene"
          ]
        },
        "GO:0004517": {
          "name": "nitric-oxide synthase activity",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity"
          ]
        },
        "GO:0001228": {
          "name": "DNA-binding transcription activator activity, RNA polymerase II-specific",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:PlanetaryEntity",
            "biolink:EnvironmentalProcess",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity"
          ]
        },
        "GO:0005634": {
          "name": "nucleus",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:OrganismalEntity",
            "biolink:AnatomicalEntity",
            "biolink:CellularComponent"
          ]
        },
        "GO:0005615": {
          "name": "extracellular space",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:OrganismalEntity",
            "biolink:AnatomicalEntity",
            "biolink:CellularComponent"
          ]
        },
        "NCBIGENE:2626": {
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:MolecularEntity",
            "biolink:GenomicEntity",
            "biolink:Gene"
          ]
        },
        "UBERON:0001062": {
          "name": "anatomical entity",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:OrganismalEntity",
            "biolink:AnatomicalEntity"
          ]
        },
        "NCBIGENE:1482": {
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:MolecularEntity",
            "biolink:GenomicEntity",
            "biolink:Gene"
          ]
        },
        "ENVO:02500000": {
          "name": "environmental system process",
          "category": [
            "biolink:NamedThing",
            "biolink:PlanetaryEntity",
            "biolink:EnvironmentalProcess"
          ]
        },
        "UniProtKB:P43694": {
          "name": "GATA4 Hsap",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:MolecularEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:Protein"
          ]
        },
        "GO:1901228": {
          "name": "positive regulation of transcription from RNA polymerase II promoter involved in heart development",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:BiologicalProcess"
          ]
        },
        "NCBIGENE:4878": {
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:MolecularEntity",
            "biolink:GenomicEntity",
            "biolink:Gene"
          ]
        },
        "GO:0005184": {
          "name": "neuropeptide hormone activity",
          "category": [
            "biolink:NamedThing",
            "biolink:BiologicalEntity",
            "biolink:PlanetaryEntity",
            "biolink:EnvironmentalProcess",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity"
          ]
        }
      },
      "edges": {
        "5522e34453d23dc5942bb93a8ad6f16d54f60c0cb8f2a3531e0b17ebb401538b": {
          "predicate": "biolink:has_input",
          "subject": "GO:1901228",
          "object": "NCBIGENE:4846"
        },
        "f75414cbaaf777cb95c4c2454bbeba9ca629eb537c4de2c22c94bf89cd308c38": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGENE:4846"
        },
        "1fad154dcfc2aedd98bacfc14407f6d8acfa65261279efc78cbb507feaa11390": {
          "predicate": "biolink:part_of",
          "subject": "ENVO:02500000",
          "object": "ENVO:02500000"
        },
        "a8eb96854360014f1d6236df3f30bed400820d3a101530775876398451f72b45": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004517",
          "object": "UniProtKB:P29474"
        },
        "923c6c4135f45cb83f5c8a175ad3e8985edb5f0f4d7b424ef00e681dbca2a009": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005634"
        },
        "c483ceef03880437dd6847a783754b409d6225eb77af77e8b9d2986d59d44ea9": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001228",
          "object": "GO:1901228"
        },
        "b1d1164fcb81d48c71cfaaccbf3ad5fb77ccd5d7201fb257778f941732be5ab2": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001228",
          "object": "NCBIGENE:1482"
        },
        "d6a82b4fbb41700178e7f5ab6b3d99216219b528da1b96935e8ddf6fa1bf33c7": {
          "predicate": "biolink:has_input",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:P01160"
        },
        "92b5ab737264ddd69632554635f397b3fb2f4ece59bfe9dbd6df6158095b277e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004517",
          "object": "NCBIGENE:4846"
        },
        "28a2093bb6cda4e62d8aa0f5704bcf5bdf70526f97cc6ca7838c98b4c8e86cfb": {
          "predicate": "biolink:part_of",
          "subject": "GO:1901228",
          "object": "ENVO:02500000"
        },
        "3b8218fe64a68a410feca862a83cf0c0483ca68c275d41c2c3f6296e3cb9e6ec": {
          "predicate": "biolink:has_input",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:P29474"
        },
        "53aed1797c45b13b0cfad43ba6c1aaf8318749400f8a2eec67c6a65bcda3b33a": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005184",
          "object": "ENVO:02500000"
        },
        "88a776183164ebb418c73d25eac02b81ef04ad05916c41dad1e3052ad01c82d2": {
          "predicate": "biolink:has_input",
          "subject": "GO:0001228",
          "object": "NCBIGENE:4878"
        },
        "1ea6230e90e4bd62c5d6169aebbdf28f93b35bdad6d39cbed45ed4828e6fa022": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005184",
          "object": "GO:0003180"
        },
        "7d3bee30fc4d5c2668a9beefdab1536a384abc0ea2f0915732eded45d2b9b195": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005184",
          "object": "GO:0005615"
        },
        "a3b2cb6eb648f35ca3cc3c558d086a33b9e81b65846f2d1075d029474f8dfecb": {
          "predicate": "biolink:has_input",
          "subject": "GO:1901228",
          "object": "NCBIGENE:4878"
        },
        "0c6516fb849f81d439dc96bae6adfe46111cdbee6ea044803290288b4d1b81ae": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001228",
          "object": "UniProtKB:P43694"
        },
        "c9c54c3a353d86bb17f7670fd02a72de5de57460759a321d5ba7c64f48da54ad": {
          "predicate": "biolink:has_input",
          "subject": "GO:0001228",
          "object": "UniProtKB:P01160"
        },
        "cee04f769f2a0ea9e52b7b8faaf33445fb77ddb0c15de12843a5d657e9d03956": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004517",
          "object": "GO:0003180"
        },
        "dac311a15ea015fa2b5eba01852bd679c4900048f9e3fe96d8426faad1666ca0": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001228",
          "object": "UBERON:0001062"
        },
        "8b2f81083911674cfb3c110009d8db66089edee0fae467e3dc5aef5f73fa804c": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004517",
          "object": "ENVO:02500000"
        },
        "143aff811d2a412052365932ce4b906bced7a42e4c361c7186699b673d46906c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001228",
          "object": "GO:0005634"
        },
        "a9c8d709c36fed59918731faf8ccaedac359173b36384a45dba3f7a6923438ca": {
          "predicate": "biolink:has_input",
          "subject": "ENVO:02500000",
          "object": "NCBIGENE:4846"
        },
        "9d91a8b96f9c92224afd837663d67b91c0d71407491e06c00a4ba6da62071d78": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1901228",
          "object": "GO:0005634"
        },
        "22fcee379b90ab63944df208f4e55fe8a4045a0f5ae70bb8e6e01f80f204eb43": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:P29474"
        },
        "e0921f74a4162df8e54ffeabf416a8d81ca6fc76d89966a1b736c048d2d41222": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001228",
          "object": "UniProtKB:P52952"
        },
        "864448225d6bb37635b82e84e2486598d6e21fc89fc2f32c8be7d57c22dc53a7": {
          "predicate": "biolink:has_input",
          "subject": "GO:1901228",
          "object": "UniProtKB:P29474"
        },
        "c7371f0842808fae27d39c85c98b4bf8fb3465b3748a80eb2b047aec4c74f04f": {
          "predicate": "biolink:positively_regulates",
          "subject": "GO:0001228",
          "object": "ENVO:02500000"
        },
        "8e6a53638953128c56cc3a83db2e2609f0e73df6b50a405923685483b7dfe53b": {
          "predicate": "biolink:part_of",
          "subject": "ENVO:02500000",
          "object": "GO:0003180"
        },
        "3e3dc9fe84adeb121950f114d8fc4c5b314b701ac2ed9860e70128f6c1ca263f": {
          "predicate": "biolink:part_of",
          "subject": "UniProtKB:P43694",
          "object": "GO:0005634",
          "attributes": [
            {
              "name": "provenance",
              "value": "http://model.geneontology.org/5fadbcf000001091",
              "type": "http://model.geneontology.org/5fadbcf000001091/5fadbcf000001093"
            }
          ]
        },
        "adaa007299e3cbd215870bbfd148d4750bd3ff2256f8693e38467b0d8f327052": {
          "predicate": "biolink:has_input",
          "subject": "GO:1901228",
          "object": "UniProtKB:P01160"
        },
        "ba3fa0f419823b0a8ac8b76004d9674fb166312b8526021280d4d9ed106494fa": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001228",
          "object": "NCBIGENE:2626"
        },
        "135ad9de83110f9e8e8b78dff7cf494985c27f2d55278c0c13546356c8e06841": {
          "predicate": "biolink:has_input",
          "subject": "GO:0001228",
          "object": "NCBIGENE:4846"
        },
        "a65aa9f5034a24ed35e8480c266d44c2768ea09059958afa2afddf630711494b": {
          "predicate": "biolink:has_input",
          "subject": "GO:0001228",
          "object": "UniProtKB:P29474"
        },
        "57cbcea92b7609648d4d1cc7487b5048b916440aca2ca04c6161f05df301df8a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005184",
          "object": "NCBIGENE:4878"
        },
        "0c87cc06c8c19749d9edf4f5da2a476421af835819c1fdd15f1bfb5c6b321bdb": {
          "predicate": "biolink:has_input",
          "subject": "ENVO:02500000",
          "object": "NCBIGENE:4878"
        },
        "821176989b9682cd26e659db4b3d88783472f60c0267fd0467b2befc5eecd74c": {
          "predicate": "biolink:positively_regulates",
          "subject": "GO:0001228",
          "object": "GO:0005184"
        },
        "a713754d6b4b839bc0eded2c0aa69f62e30f3d1a008f5bcafd8ef18d21bf4763": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005184",
          "object": "UniProtKB:P01160"
        },
        "9a4b75558fb5a67df45d997830dbee97c86ee0e00c5b65e74d941d912f1eabc8": {
          "predicate": "biolink:part_of",
          "subject": "GO:1901228",
          "object": "GO:0003180"
        },
        "fbde202d66c53d630483a3f942a88129604324335bb2e1932dd360fa1a99d074": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001228",
          "object": "ENVO:02500000"
        },
        "8d392c4e3a60664ff8a5ff7c4af1a76816ce083dd4dd6083dd065ea3d18c2997": {
          "predicate": "biolink:positively_regulates",
          "subject": "GO:0001228",
          "object": "GO:0004517"
        }
      }
    },
    "results": [
      {
        "node_bindings": {
          "n0": [
            {
              "id": "UniProtKB:P43694"
            }
          ],
          "n1": [
            {
              "id": "GO:0005634"
            }
          ]
        },
        "edge_bindings": {
          "e0": [
            {
              "id": "3e3dc9fe84adeb121950f114d8fc4c5b314b701ac2ed9860e70128f6c1ca263f"
            }
          ]
        }
      }
    ]
  },
  "status": "Success"
}
```
**Note:** The response above is obtained when the limit is set to 1. This is done here just for demonstration purpose because the full response without any limit is quite large.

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
**Curl command for the query above:**

```
curl -X POST "https://stars-app.renci.org/cam-kp/query?limit=1" -H  "accept: application/json" -H  "Content-Type: application/json" -d "{\"message\":{\"query_graph\":{\"nodes\":{\"n0\":{\"category\":\"biolink:BiologicalProcessOrActivity\"},\"n1\":{\"category\":\"biolink:AnatomicalEntity\",\"id\":\"GO:0005737\"}},\"edges\":{\"e0\":{\"subject\":\"n0\",\"object\":\"n1\",\"predicate\":\"biolink:occurs_in\"}}}}}"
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
**Curl command for the query above:**

```
curl -X POST "https://stars-app.renci.org/cam-kp/query?limit=1" -H  "accept: application/json" -H  "Content-Type: application/json" -d "{\"message\":{\"query_graph\":{\"nodes\":{\"n0\":{\"category\":\"biolink:GeneOrGeneProduct\"},\"n1\":{\"category\":\"biolink:GeneOrGeneProduct\",\"id\":\"UniProtKB:Q9HC97\"},\"n2\":{\"category\":\"biolink:AnatomicalEntity\",\"id\":\"CL:0000738\"}},\"edges\":{\"e0\":{\"subject\":\"n0\",\"object\":\"n1\",\"predicate\":\"biolink:affects_activity_of\"},\"e1\":{\"subject\":\"n1\",\"object\":\"n2\",\"predicate\":\"biolink:part_of\"}}}}}"
```

### Common Errors