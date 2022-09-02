### 1. Find genes or gene products present in the nucleus (GO:0005634).

```json
{
  "message": {
    "query_graph": {
      "nodes": {
        "n0": {
          "categories": ["biolink:GeneOrGeneProduct"]
        },
        "n1": {
          "categories": ["biolink:AnatomicalEntity"],
          "ids": ["GO:0005634"]
        }
      },
      "edges": {
        "e0": {
          "subject": "n0",
          "object": "n1",
          "predicates": ["biolink:part_of"]
        }
      }
    }
  }
}
```

**Curl command for the query above:**

```
curl -X POST "https://cam-kp-api.renci.org/1.3.0/query?limit=10" -H  "accept: application/json" -H  "Content-Type: application/json" -d "{\"message\":{\"query_graph\":{\"nodes\":{\"n0\":{\"categories\":[\"biolink:GeneOrGeneProduct\"]},\"n1\":{\"categories\":[\"biolink:AnatomicalEntity\"],\"ids\":[\"GO:0005634\"]}},\"edges\":{\"e0\":{\"subject\":\"n0\",\"object\":\"n1\",\"predicates\":[\"biolink:part_of\"]}}}}}"
```

The 'limit' parameter above is an optional parameter that is not a part of the current TRAPI standards.

The response should be similar to:

```json
{
  "message": {
    "query_graph": {
      "nodes": {
        "n0": {
          "categories": [
            "biolink:GeneOrGeneProduct"
          ]
        },
        "n1": {
          "ids": [
            "GO:0005634"
          ],
          "categories": [
            "biolink:AnatomicalEntity"
          ]
        }
      },
      "edges": {
        "e0": {
          "predicates": [
            "biolink:part_of"
          ],
          "subject": "n0",
          "object": "n1"
        }
      }
    },
    "knowledge_graph": {
      "nodes": {
        "NCBIGene:89780": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0005719": {
          "categories": []
        },
        "UniProtKB:O14641": {
          "name": "DVL2 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "NCBIGene:6591": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0003682": {
          "name": "chromatin binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "UniProtKB:O75084": {
          "name": "FZD7 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0030877": {
          "name": "beta-catenin destruction complex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0035326": {
          "categories": []
        },
        "NCBIGene:1855": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0001085": {
          "categories": []
        },
        "GO:0045295": {
          "name": "gamma-catenin binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0000977": {
          "name": "RNA polymerase II transcription regulatory region sequence-specific DNA binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0005925": {
          "name": "focal adhesion",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0005524": {
          "name": "ATP binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0042803": {
          "name": "protein homodimerization activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0001078": {
          "categories": []
        },
        "GO:0070412": {
          "name": "R-SMAD binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0030331": {
          "name": "estrogen receptor binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UniProtKB:Q9BZK7": {
          "name": "TBL1XR1 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "NCBIGene:6907": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "NCBIGene:2932": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0005913": {
          "categories": []
        },
        "GO:0000118": {
          "name": "histone deacetylase complex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "NCBIGene:10076": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "UniProtKB:Q00604": {
          "name": "NDP Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0005109": {
          "name": "frizzled binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0042393": {
          "name": "histone binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "NCBIGene:8322": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0070888": {
          "name": "E-box binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0019904": {
          "name": "protein domain specific binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "NCBIGene:51176": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0009898": {
          "name": "cytoplasmic side of plasma membrane",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "UniProtKB:O43623": {
          "name": "SNAI2 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0004674": {
          "name": "protein serine/threonine kinase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0048471": {
          "name": "perinuclear region of cytoplasm",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "NCBIGene:2535": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "ECO:0000353": {
          "name": "physical interaction evidence used in manual assertion",
          "categories": [
            "biolink:EvidenceType",
            "biolink:InformationContentEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0043565": {
          "name": "sequence-specific DNA binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0042813": {
          "name": "Wnt-activated receptor activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:1904928": {
          "name": "coreceptor activity involved in canonical Wnt signaling pathway",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0070411": {
          "name": "I-SMAD binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UniProtKB:Q9NPG1": {
          "name": "FZD3 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0003714": {
          "name": "transcription corepressor activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0005829": {
          "name": "cytosol",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0005813": {
          "name": "centrosome",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "UniProtKB:P35222": {
          "name": "CTNNB1 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0035064": {
          "name": "methylated histone binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0045296": {
          "name": "cadherin binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0070369": {
          "name": "beta-catenin-TCF7L2 complex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "NCBIGene:7855": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0019210": {
          "name": "kinase inhibitor activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "NCBIGene:1857": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "UniProtKB:Q9ULV1": {
          "name": "FZD4 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0047485": {
          "name": "protein N-terminus binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UniProtKB:P60484": {
          "name": "PTEN Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0005125": {
          "name": "cytokine activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0003678": {
          "name": "DNA helicase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0050321": {
          "name": "tau-protein kinase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0008013": {
          "name": "beta-catenin binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UniProtKB:P49841": {
          "name": "GSK3B Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0004725": {
          "name": "protein tyrosine phosphatase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UniProtKB:Q13467": {
          "name": "FZD5 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "ECO:0000314": {
          "name": "direct assay evidence used in manual assertion",
          "categories": [
            "biolink:EvidenceType",
            "biolink:InformationContentEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0019900": {
          "name": "kinase binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0031625": {
          "name": "ubiquitin protein ligase binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "NCBIGene:7473": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0005578": {
          "categories": []
        },
        "GO:0000978": {
          "name": "RNA polymerase II cis-regulatory region sequence-specific DNA binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "NCBIGene:57680": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "UniProtKB:Q92729": {
          "name": "PTPRU Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "UniProtKB:Q92997": {
          "name": "DVL3 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "NCBIGene:5728": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "UniProtKB:Q9UP38": {
          "name": "FZD1 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "NCBIGene:1499": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0060070": {
          "name": "canonical Wnt signaling pathway",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcess",
            "biolink:BiologicalProcessOrActivity",
            "biolink:NamedThing",
            "biolink:Pathway"
          ]
        },
        "GO:0008022": {
          "name": "protein C-terminus binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0000790": {
          "categories": []
        },
        "UniProtKB:P56703": {
          "name": "WNT3 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0019901": {
          "name": "protein kinase binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UniProtKB:O14640": {
          "name": "DVL1 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "NCBIGene:1856": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0051717": {
          "name": "inositol-1,3,4,5-tetrakisphosphate 3-phosphatase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0004438": {
          "name": "phosphatidylinositol-3-phosphatase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0004197": {
          "name": "cysteine-type endopeptidase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0071944": {
          "name": "cell periphery",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0002020": {
          "name": "protease binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0043234": {
          "categories": []
        },
        "GO:0070016": {
          "name": "armadillo repeat domain binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UniProtKB:P01106": {
          "name": "MYC Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0030426": {
          "name": "growth cone",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0042995": {
          "name": "cell projection",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0009986": {
          "name": "cell surface",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0016323": {
          "name": "basolateral plasma membrane",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0001228": {
          "name": "DNA-binding transcription activator activity, RNA polymerase II-specific",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0034236": {
          "name": "protein kinase A catalytic subunit binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:1990188": {
          "name": "euchromatin binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0044212": {
          "categories": []
        },
        "UniProtKB:O00755": {
          "name": "WNT7A Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "ENVO:02500000": {
          "name": "environmental system process",
          "categories": [
            "biolink:EnvironmentalProcess",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0005730": {
          "name": "nucleolus",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "ECO:0000316": {
          "name": "genetic interaction evidence used in manual assertion",
          "categories": [
            "biolink:EvidenceType",
            "biolink:InformationContentEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0016324": {
          "name": "apical plasma membrane",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:1990851": {
          "name": "Wnt-Frizzled-LRP5/6 complex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0010997": {
          "name": "anaphase-promoting complex binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0004722": {
          "name": "protein serine/threonine phosphatase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0008094": {
          "name": "ATPase, acting on DNA",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0008144": {
          "name": "drug binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0005634": {
          "name": "nucleus",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0043005": {
          "name": "neuron projection",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "UniProtKB:O60907": {
          "name": "TBL1X Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "NCBIGene:4693": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0008134": {
          "name": "transcription factor binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0017053": {
          "name": "transcription repressor complex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0030165": {
          "name": "PDZ domain binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "NCBIGene:4040": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0005769": {
          "name": "early endosome",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "UniProtKB:O75581": {
          "name": "LRP6 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0016328": {
          "name": "lateral plasma membrane",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "UniProtKB:Q8N474": {
          "name": "SFRP1 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0005911": {
          "name": "cell-cell junction",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "UniProtKB:Q14332": {
          "name": "FZD2 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "NCBIGene:7476": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "NCBIGene:6422": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0042802": {
          "name": "identical protein binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0030284": {
          "name": "estrogen receptor activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "UniProtKB:Q9UJU2": {
          "name": "LEF1 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0031012": {
          "name": "extracellular matrix",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0019899": {
          "name": "enzyme binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "NCBIGene:8325": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0044325": {
          "name": "ion channel binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0046982": {
          "name": "protein heterodimerization activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0016342": {
          "name": "catenin complex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0005622": {
          "name": "intracellular anatomical structure",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0005654": {
          "name": "nucleoplasm",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0031410": {
          "name": "cytoplasmic vesicle",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0005041": {
          "name": "low-density lipoprotein particle receptor activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0003677": {
          "name": "DNA binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UniProtKB:Q9HCK8": {
          "name": "CHD8 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0005901": {
          "name": "caveola",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0005615": {
          "name": "extracellular space",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0043027": {
          "name": "cysteine-type endopeptidase inhibitor activity involved in apoptotic process",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UniProtKB:Q9H461": {
          "name": "FZD8 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0070062": {
          "name": "extracellular exosome",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0071339": {
          "name": "MLL1 complex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "NCBIGene:7976": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0016314": {
          "name": "phosphatidylinositol-3,4,5-trisphosphate 3-phosphatase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0005876": {
          "name": "spindle microtubule",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "BFO:0000040": {
          "name": "material entity",
          "categories": [
            "biolink:NamedThing"
          ]
        },
        "GO:0019955": {
          "name": "cytokine binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0001102": {
          "categories": []
        },
        "GO:0019903": {
          "name": "protein phosphatase binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0032993": {
          "name": "protein-DNA complex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "NCBIGene:4609": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0032403": {
          "categories": []
        },
        "GO:0048018": {
          "name": "receptor ligand activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0045294": {
          "name": "alpha-catenin binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "NCBIGene:7472": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0070742": {
          "name": "C2H2 zinc finger domain binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0005938": {
          "name": "cell cortex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "ECO:0000315": {
          "name": "mutant phenotype evidence used in manual assertion",
          "categories": [
            "biolink:EvidenceType",
            "biolink:InformationContentEntity",
            "biolink:NamedThing"
          ]
        },
        "NCBIGene:8324": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0003713": {
          "name": "transcription coactivator activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0005886": {
          "name": "plasma membrane",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "UniProtKB:P04628": {
          "name": "WNT1 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "UniProtKB:P56704": {
          "name": "WNT3A Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "NCBIGene:7471": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0051800": {
          "name": "phosphatidylinositol-3,4-bisphosphate 3-phosphatase activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0005794": {
          "name": "Golgi apparatus",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0017147": {
          "name": "Wnt-protein binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "UBERON:0001062": {
          "name": "anatomical entity",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0019534": {
          "name": "toxin transmembrane transporter activity",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:MolecularActivity",
            "biolink:NamedThing"
          ]
        },
        "GO:0001077": {
          "categories": []
        },
        "UniProtKB:P09544": {
          "name": "WNT2 Hsap",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:ChemicalSubstance",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing",
            "biolink:Protein"
          ]
        },
        "GO:0070491": {
          "categories": []
        },
        "NCBIGene:79718": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "NCBIGene:8321": {
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:Gene",
            "biolink:GenomicEntity",
            "biolink:MolecularEntity",
            "biolink:NamedThing"
          ]
        },
        "GO:0051059": {
          "name": "NF-kappaB binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0008201": {
          "name": "heparin binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0005737": {
          "name": "cytoplasm",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        },
        "GO:0002039": {
          "name": "p53 binding",
          "categories": [
            "biolink:BiologicalEntity",
            "biolink:BiologicalProcessOrActivity",
            "biolink:EnvironmentalProcess",
            "biolink:MolecularActivity",
            "biolink:NamedThing",
            "biolink:PlanetaryEntity"
          ]
        },
        "GO:0005667": {
          "name": "transcription regulator complex",
          "categories": [
            "biolink:AnatomicalEntity",
            "biolink:BiologicalEntity",
            "biolink:CellularComponent",
            "biolink:NamedThing",
            "biolink:OrganismalEntity"
          ]
        }
      },
      "edges": {
        "d71013e4b8b1ad725448cca86603fc262f3027ba50453c6b6f6c3cc0b5e6f2cc": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044212",
          "object": "UniProtKB:Q9BZK7"
        },
        "830718bdb20528545021e2dac3546f040840a0fa247d4eff32bf8b45f1d61966": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:1857"
        },
        "95810c634d68d26e9263f247215d34390773c5ea094d45260066c1355d6e297f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0005737"
        },
        "eeb4d35efe8b1398cd8f0f9b60914c987a7881ed41db3d89fb92677fe8e524c5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005737"
        },
        "4b93790bca85acc405532faabd881399ada8008f0859302ed19d654818f8dad3": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019899",
          "object": "ENVO:02500000"
        },
        "aeaa974f2a0bb9a83d46919400dca02da8f5b0a2da1ec5b7c31c0bcc843351f4": {
          "predicate": "biolink:part_of",
          "subject": "GO:0044325",
          "object": "GO:0060070"
        },
        "9f58fc40497959dc9f5523000c7bff67c5307cbaada109ce8a9e2e8dc873a3ac": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001078",
          "object": "GO:0060070"
        },
        "9270a9703bc8288c2903c6adca8fe3c8c3e19b8cf934a7eb6f72a06bd1ba6530": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008094",
          "object": "UBERON:0001062"
        },
        "986ef15ed56b8c3d0101b4e0f13697253026607529d0fad9b804d796e0fd537b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001228",
          "object": "NCBIGene:51176"
        },
        "0f37c078628126b783e534345c84b23270f572f3e0c78d5648e68d73402a0e8a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003678",
          "object": "GO:0005634"
        },
        "0d339cff885a420b9af0e85eaaf43e4104d6c245cfa6bf514e61a6dbcdc6ba5c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0043005"
        },
        "e1055d8cfd069d44183dc6798fd9c596f4ffd75d726039bc3d73775a890bf1d5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0016328"
        },
        "cc7e8d3e4b90affa1d78c5b870b9e918f2ca5db979e201b47c029a649b8bd6d1": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042802",
          "object": "NCBIGene:6422"
        },
        "8f469bc44274046862fbf76754a890df6e2201b831a493d477492c398ddd8517": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0071944"
        },
        "6bf2cc72513fb7576ab9bf86acaf684bdae2b6f0436a7e949fe32c864acf49ba": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0032993"
        },
        "c7f8f0e3515cff4e51d4279e4c7f65bdd33f80599fb045cd15e5b2c1f357078c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051800",
          "object": "GO:0016324"
        },
        "1bfff49650a7c378b4090691769c548880179fc018abf7f58d3f232d02532432": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0002039",
          "object": "GO:0005886"
        },
        "165274898074b469e5d1f2519bc2e89f3698e5eb35e0c0d40dac5cb793a48918": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "NCBIGene:8324"
        },
        "9b9a2647785e908998e1e7fb2970cdc9044a140d20e4ed648f8235d8ed9b7ba6": {
          "predicate": "biolink:part_of",
          "subject": "GO:0000978",
          "object": "GO:0060070"
        },
        "787bf8443c1d4bfe8150c2c2bbd4932fd3b4957d7f7ea9fbdd09ca8e7612d5e3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003713",
          "object": "UniProtKB:P35222"
        },
        "f5871c1bf2dd8cb5eb68dfeaf2c153f998fc44c1b9a890abe5e68f2c68a1e52c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0047485",
          "object": "GO:0005634"
        },
        "03373d2068535eb163f958ad09ed2c6b1c46dfe1ececb87cb7801ab2bd73c4d7": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001078",
          "object": "UBERON:0001062"
        },
        "bede5f9df1758eada0a113149fd529ec6d9e9d55cc80b45b2f4d7b6d75efd9e8": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:1856"
        },
        "4815cb524a16293a0cfaf223e51bbdd1024b9151cf00146e63da16f934dd6b94": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0002020",
          "object": "NCBIGene:1857"
        },
        "220dbb022c7aacec0d9a7dccb76bec8ad8d665aeca78756d924de42f4e350ef0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0071944"
        },
        "efd0ea68660adf55a6c38beb7aebde1387f832674452cf27f35fe608ec80dd29": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005876"
        },
        "957b75a343585dc42f4cc8856fe1471377449affd14d9baca9c39eda2e54daf0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0005938"
        },
        "2ddb6765f2b42c4bdcf633098a857112c907bbc186b79b65c389c37e4ec855a9": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0045294",
          "object": "UniProtKB:P35222"
        },
        "864e52d8cfd0a690fc682c6b2bb778ed542e2729b25d06840e1acd7e37f2cd51": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0070062"
        },
        "15b262bd600c193053667484d59a20ff385f73eb792b5665f76ec781c8690e87": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0030877"
        },
        "6f6bc15650d19161aee2e61d306289789b168edc731e578672b4dc67a93df345": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0005911"
        },
        "1449810159df5a79e67434c7d7f56cccc70eac19ea1d6c191f6f6280f996d4bf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019904",
          "object": "GO:0005876"
        },
        "bb03c78f0c1121a6d6b8c5b390afb30d56c10586c461c5e4d83b65cc3acb2c4d": {
          "predicate": "biolink:part_of",
          "subject": "GO:0030284",
          "object": "ENVO:02500000"
        },
        "dcef7795163a5633ffcdeab2636f79b2dd25226a8261f8a4de23fddd4c04aaf9": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030331",
          "object": "UniProtKB:Q9UJU2"
        },
        "c0fad084d561b663e2c439ebe41e0ed74d8bdb3901746cabacc5ed9aa4595761": {
          "predicate": "biolink:part_of",
          "subject": "GO:0030331",
          "object": "GO:0060070"
        },
        "f9f21ff87e688d5bdda9ac3d3f3f7a3b6d6bc0afe220ad433706b71dcccea34b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0050321",
          "object": "GO:0005886"
        },
        "cdf1e3074da988c82a973cb7b320d0621a456cfeda2f993f24c57f5974c3b44f": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "NCBIGene:6422"
        },
        "6a697e8d7467d4e54b92e485890392882980c19b91501a2a087377dc94b2c007": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0048471"
        },
        "9c7af1d463f64fdb89f641509b2c7a6b9c8142b4593f9c36f67b142a9eda4042": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070016",
          "object": "GO:0005667"
        },
        "ce13cf136ea0285cfb6ed5fee50a7f445be2b4e344a55e82d6ffa539be5b0f31": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0048471"
        },
        "dc6de4065c6229b3b53f4f0d704d70d166237d20654607c867c83a7104eba4ad": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0005925"
        },
        "eca76e7ddd12c77fafef6b038543cb93e2dbd9bae3346242efa94673ddd316bf": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "UniProtKB:Q9HCK8"
        },
        "8aaf22e9375c7ed3dd3427a259e10cf046129134b6bd62e887cdf5147a8eac71": {
          "predicate": "biolink:part_of",
          "subject": "GO:0045295",
          "object": "GO:0060070"
        },
        "dedb60beea59a4de06a46d51d00d4db99d944c9cf414a9e8494f85d87f2d4e57": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0005829"
        },
        "72727b6aea4b4eea33785d05ae36f5f0684fd3b37b2ba7eeb8055a726e98eefe": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0032403",
          "object": "UniProtKB:P01106"
        },
        "f2e2bdae562ba6f9f5191fd414357a23956fec73fda0d3ad2cd6ab53a007aa16": {
          "predicate": "biolink:part_of",
          "subject": "GO:0017147",
          "object": "GO:0060070"
        },
        "765d3638253f09dd087f3a3a453f62ad54f1cd08674fa8fb7447895af6145a01": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0035064",
          "object": "NCBIGene:57680"
        },
        "1d3d0cc218d51dcf4caf0514897b94eb14052ddc12eea6fa0b2f03c57a0bc3e2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019534",
          "object": "GO:0005794"
        },
        "f75c481e482b076ca4c4c9257e96de074299f75feeb652c3a66ea97aac3b50a7": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004674",
          "object": "UBERON:0001062"
        },
        "c89216c422b7786bdd6017c534e0bb986041b4b1cda6dcc4ad8edb753ca12bf6": {
          "predicate": "biolink:part_of",
          "subject": "GO:0035326",
          "object": "ENVO:02500000"
        },
        "0e0cde8a893a5542e62aff3e41c8b643916e2041871d10ca87c95b74dee68b46": {
          "predicate": "biolink:part_of",
          "subject": "GO:0047485",
          "object": "GO:0060070"
        },
        "1875f4aabe19f04e3ebda3193c465d1b6c170455159d611e09a78a64adf2ddf9": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0032403",
          "object": "UBERON:0001062"
        },
        "c85245e39f9b41678778e9ce5e619b54811c4ed695dd0067a5ed28c05f301f2f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003677",
          "object": "GO:0005634"
        },
        "68d52240fe15c08486a4cff4a7b01b8f5d8cf5e829ecf276868fa5983f8a0ce9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0016323"
        },
        "1ec535a2e2498db2a17d51aee4a414c80e79cc1a2538c8a27431b07f6da5b1b9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005622"
        },
        "49dc05b522aa809b3c15901d3c5feea76fc62cf5e4ca457faf16af771f26c97d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0005634"
        },
        "05bedb901dbc89228d9aa649f77a9bdeca3a80e6d034fbadb349da0501269642": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0035326",
          "object": "GO:0005634"
        },
        "979c5ce19645972e20ef944922d0e2f96cf3c58640f05cd0034e91f678698e98": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042803",
          "object": "NCBIGene:4693"
        },
        "f3e769ee647c91eaefc0daf583692c32dc67b406ffeeb8998df9fb3d134064b4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1904928",
          "object": "GO:0005886"
        },
        "d81bc2b61b47e55bb9e7f2043f67949eb2b487b50a9b07f7408652f22afb122c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0034236",
          "object": "NCBIGene:2932"
        },
        "4f194844aa439ba95d7742e1214bdd887bd28bb1a7f99d99d4453384366907a5": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:1904928",
          "object": "UniProtKB:O75581"
        },
        "771f4defc1a31956c415239ee7ae607bf89e1109bf39caf5fe38ffc27f3cac41": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008094",
          "object": "GO:0060070"
        },
        "c68185c5073a432e5c11cab861012aad3f160333258b3a3c23b4fcc8dd98d9bc": {
          "predicate": "biolink:part_of",
          "subject": "GO:1990188",
          "object": "GO:0060070"
        },
        "a7a55a25fc4401810ff38988ea840640f8a082005a5e987e99408dd74b0de2fa": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0005634"
        },
        "473d4057e49ad2431d4b6d118f6d733c55555bb0ca7bf3eabfab0fd2b3da682d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0051059",
          "object": "UniProtKB:P49841"
        },
        "5398f9aa9294f484cecb1fbcf6f53ec3aace1558396e64a8fe73e1c9a3a1ec05": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008144",
          "object": "GO:0005622"
        },
        "83245fdc39390226cf2da36755b2233a91d4400ae898974b5827cc4fd0632f6d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005041",
          "object": "UniProtKB:O75581"
        },
        "c2af51928373eae8cb9adf3d015d72eb2282c0243f3e73f86a9ffa5fd59d6870": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005578"
        },
        "bb5c873314a2a9990b90639f31a64cfdb0e3d917cabcb28805413f91bfa310fa": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "NCBIGene:8321"
        },
        "b3c62b4e09dca77196ebfd5051f2b526c65f3333ba1e7778f55fed519494c7e6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0071944"
        },
        "6f9310484dfbf04d0bb0ba3b7a38a82428bfb9c702b59b50b8d2b26a07af874d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0030877"
        },
        "e808ddc4a1f2c954a8a824f3f0df5c2c6671e45ae8e5b4d64ed82cb7e1f726b5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0005886"
        },
        "5ec086007240df2d25febe753795818441222b5762835063c273242d4d2ec86a": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005667"
        },
        "b95b6f48cd8978ac4e11be2552de77caaff90389349decda20c5887507cdb646": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0016323"
        },
        "95a3b66c8667d95ca6387daa4e8e628a34616a8ba82765af8f40bcbae8284d29": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005925"
        },
        "c644f4671c5cbd3ff23cd74848da423d9bea344032e504c9579c35b8d38104d4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0005719"
        },
        "a3aba9af0c8d7e7d1f82f71e5fc169cd2b6ac8d341a26435fc46ee2da9669c29": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0016314",
          "object": "GO:0005634"
        },
        "dda2db77cbc85852fc5d9816e19cde6c42a0a75cf6902459f380baa6cd367841": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042393",
          "object": "NCBIGene:51176"
        },
        "28c136e5f734ee92cc3d84bfe26c6d27ac7de4504963991ee53e6f03f1a3e3c2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019210",
          "object": "GO:0005901"
        },
        "1f5e20fd6b2b49fb5939da15d7493628ed12ce7dc073c8696908da10e58c0c46": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0005886"
        },
        "df57292286192db7db77e4b85ca0e388669ba4b34474629576f086f8f3a2c41d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042393",
          "object": "UniProtKB:O60907"
        },
        "6b6c9a93c99b4cbe931303fb3f2395204a992e90c12544f5b485f4932e42316d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:1990188",
          "object": "UniProtKB:P35222"
        },
        "6e092c168b8a6527b4fe203e6c0212f00270dbadf64d5ef20bb3f9967739c155": {
          "predicate": "biolink:part_of",
          "subject": "UniProtKB:P35222",
          "object": "GO:0005634",
          "attributes": [
            {
              "attribute_type_id": "http://model.geneontology.org/5667fdd400000892/5667fdd400000909",
              "original_attribute_name": "provenance",
              "value": [
                "http://model.geneontology.org/5667fdd400000892"
              ],
              "value_type_id": "UniProtKB:P35222"
            }
          ]
        },
        "0598cfbc0fa419a6b1cc0612540fb0bc9ae7031cb83732a032907d75973a27a2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0002039",
          "object": "GO:0005813"
        },
        "c5ed511c406cb794360fedfc3025e18e8e86febbfab2b277926afcb02051619d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004722",
          "object": "UniProtKB:P60484"
        },
        "0f2a4d1192c1a701b77025718d78bc706f17f67175868c237a6aa555af10b378": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0005913"
        },
        "b29cbd55fd1734f84df0273b027ed1f5eb36b67809ca9f6e09fc29bebba64f4a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001085",
          "object": "UniProtKB:P49841"
        },
        "77167a9ea0303479a7dd6793472009adbad4a2616c20dec706b16f194401a0da": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "UniProtKB:P60484"
        },
        "6a88c2ad2a7f1893640aa2ef88921476c2edb5f5f4dbc5900aa6b1aca9ad84bb": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019903",
          "object": "ENVO:02500000"
        },
        "94842303d29096e65f53cd635540094ecca692218e34a57eebb67dfbbf4722f6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0035326",
          "object": "GO:0032993"
        },
        "e106a4030e7a1506f645a166cd3fcd01c35fe0ea09764c17e71cda9d965e962f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0000978",
          "object": "GO:0043234"
        },
        "33b93cc496b73eec961c587dad3b39557af5c9fbe036ccd284373bf0b198bbba": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070411",
          "object": "GO:0060070"
        },
        "dc9f8f87ec57b2e1ea9ef35d7a67ed79583c943453071b11c92086795419e834": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004438",
          "object": "GO:0042995"
        },
        "24178dbe65a0254788811cc16efeb53c389f375824b1e7f944faba7373e04689": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0005913"
        },
        "0fc4cb2a775860dfdb742acb0af020202e4a449b186cb69b27e6c864140cd1b9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0000977",
          "object": "GO:0005667"
        },
        "33946bd632674af886aee0b050cd4617e6c51e5ca8d9b507ec670ada3f0078e8": {
          "predicate": "biolink:part_of",
          "subject": "GO:0016314",
          "object": "ENVO:02500000"
        },
        "401c11b236276f180fcfcf305c7dc0c268b2fad4be89e13c5696e27c72fbafdf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0005719"
        },
        "e19214022475d1572c995d834f658d19af4492524be6adea1f72f66f045ce21b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0051717",
          "object": "UniProtKB:P60484"
        },
        "25d0daedac13c4631ca9814a33bfd3eb1a68eb1a2d77adf08782902814d9f192": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0005813"
        },
        "cb896b947a6063439b8ed570a9b3ec6f1f88824c911d3a53e7619eea71eb6fda": {
          "predicate": "biolink:part_of",
          "subject": "GO:0050321",
          "object": "GO:0060070"
        },
        "7da747d5cfc0d4d50d79ea7fe46e5104b3a7612b36d23ee86d99ba27a714482c": {
          "predicate": "biolink:part_of",
          "subject": "GO:0016314",
          "object": "GO:0060070"
        },
        "e7761c97445f5ab7081c0b3dc2eebe2e64943b60aaee04eb953ee4565f349b91": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044212",
          "object": "UniProtKB:P35222"
        },
        "2277fc223d6766dfffbec76eeb0a2df2304a6bf6b016dd0c15cf277d7ba7bc73": {
          "predicate": "biolink:part_of",
          "subject": "GO:0030165",
          "object": "GO:0060070"
        },
        "fb446ddf3ff6c24c37c8aec417d498faf5d215f7aef974a1859050c8c18ed722": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0016314",
          "object": "GO:0005737"
        },
        "70413fcd531710fc2d7c91e500a1199783fb16707e7ea9281a9b693b63cb56b8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030284",
          "object": "GO:0005737"
        },
        "f03d2bdaf0a0aa0d25f16a27b806c390baef3cfd8ee5b41f2d448e7fe24559a8": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004438",
          "object": "ENVO:02500000"
        },
        "16efb0b2ff6fcc762b1e30faab0ad43c6994703572806826dfb73b7640fa4059": {
          "predicate": "biolink:part_of",
          "subject": "GO:0042393",
          "object": "GO:0060070"
        },
        "e42b2ec385e1e7e647459646f476a396eb913de3ac0dc3fc851f190e66f88200": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042813",
          "object": "GO:0009986"
        },
        "021fb6007cc747222b1ec8f1676783fd30c8eeb8de9923c2fb10eadd56ec20ae": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "BFO:0000040"
        },
        "9a687b9acca8c0c63d999b4913ca3def18341c1131cf38b23844472265a32ae2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019899",
          "object": "GO:0009898"
        },
        "5d3aaf6aaeb228613ff598c73ed1195bda317f6fd6ffa36d952080ddc5d57f27": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070412",
          "object": "ENVO:02500000"
        },
        "1b2c6391ca74c0d1467104e84d08b80418d1a39747c5e91fd5b87c417c53072d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001077",
          "object": "UBERON:0001062"
        },
        "c715e69670d34893e61abdaba2047057aa4b8dda84183720745f0898ffbd0462": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1904928",
          "object": "GO:0005769"
        },
        "66bc1a29f201609fb28569e4150f29d3b8e92b9ffea45c858a0f0271402200aa": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0035326",
          "object": "GO:0005667"
        },
        "d30b063a847ebbe35e8ea327ec2e8c4bcf8cace1ca6efe30d0013422e4531226": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003678",
          "object": "UBERON:0001062"
        },
        "997b004623a1587df362cf05985e0d1b92b41a86e550663b7899eb2be1002927": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008144",
          "object": "GO:0005578"
        },
        "bfb6d520043812cf0b90ae31e83095f6f734b8c118a203d3e556fefb5dc37489": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070742",
          "object": "GO:0032993"
        },
        "315e6b5a0016e0660ed7157d8e8b95fdc93a5dc9d8b7016621a71a5808534640": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "BFO:0000040"
        },
        "37a6a509cd23f4cc48a44e04bd4bf349eb95eb79c9c6612109c6839f72b6e288": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0002039",
          "object": "GO:0005654"
        },
        "3d490ff02f9e5893cb626043422c41a7b80394bcd6cc42c1163a167b17672d93": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0070369"
        },
        "5de0d5525715a962eccce9d3cdcf5caa0195bb9c039f67efd2b78d6aecbda089": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005041",
          "object": "ENVO:02500000"
        },
        "c1cadef21679fb7f468b51d4c6335a3774e557146d7c4b58c8062bbbbb9a8592": {
          "predicate": "biolink:part_of",
          "subject": "GO:0002020",
          "object": "GO:0060070"
        },
        "35e802f8822230a0c30f045a74668d1771adf95f459476b57fd925e4189c7413": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0005654"
        },
        "87ee26cf18bf828aa62d076e2b17665def6dd4dc415b6e94705870eae2088303": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0000977",
          "object": "GO:0005634"
        },
        "19876a1846b14b6d97f4d53de6498bf0149f0c320316a4b3931394b1e6050895": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019903",
          "object": "NCBIGene:1499"
        },
        "680f22ef37aa62c8e971e129e6b475c6505f0b64119c94af0bc489ce1e13af4b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004722",
          "object": "GO:0005886"
        },
        "1a94260ba0b7929d8a22e8f3345188038930046083f7dbe44b5e599b06b3b161": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042802",
          "object": "NCBIGene:1856"
        },
        "567d6b55531b26bcd464e692384958c9dfb111c7f4108beed151079cbaf51696": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0005634"
        },
        "f4d310e940d95890e3aa5463d25459eefa7c8e84e9a5e60388cda7ebb234e8cc": {
          "predicate": "biolink:part_of",
          "subject": "GO:0051059",
          "object": "GO:0060070"
        },
        "6939d4bc8e28bb2b7af377f36c1796b1f68bb91497182c609380f92aacc586d8": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001102",
          "object": "UniProtKB:P35222"
        },
        "a1eacacc3b9541b7e6364d00dd6f3e5f9db04aa124fa130c161fc02c5cee5d15": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003677",
          "object": "GO:0060070"
        },
        "04ee7f691a6872e2d03e00fe92378ebfd651133045d9597d609027646cd7f39f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070491",
          "object": "GO:0005634"
        },
        "147e7339db748e1aaa683bb18638d9a90b9f62be5c833dd3cc182373d61e9184": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0031625",
          "object": "UniProtKB:P49841"
        },
        "f68063f48a6cf4a2ad48baba91676559372d92fdacb8bb4913394b19e923cd15": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001102",
          "object": "NCBIGene:1499"
        },
        "126b0a1feeb7d7a80e0c657f5fbd642e8d99725640cd603c7851d3d3143c7dc8": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:O75581"
        },
        "efa428cec1c3de13d0325e595ae02ad003fc0738bad489567be8260e35d24332": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0005829"
        },
        "f9648db795a36967e3bfe79a9901f6e83c72532d070b050258d1ce1917e792d4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0016342"
        },
        "5f5197a0951728cb177931d321e1fe721c872b9589765446dd7e1df9b7cbfec0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003677",
          "object": "GO:0005654"
        },
        "10a9498b097f5a74c7b3ec6348ff31431f5865a41763e59cdf6adbe4ca8da6c0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004725",
          "object": "GO:0016324"
        },
        "2a921ccf03b613886fa128dc03b7bf64028d9c88bd135ca7f5cddce7740820e5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005041",
          "object": "GO:0005769"
        },
        "68543af2a80c2324a9ac7a9d0c8536757e566d2838d5771f6de4c4259c1edd70": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0046982",
          "object": "NCBIGene:1857"
        },
        "b2a923ae39e29ec2c3a524f32d091ece4c32e0fb2a86172042bd24fdafc2aba2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005925"
        },
        "fc5655ea296f095d199a0708c957cdf30f95a744121d5dfae4470734fd76ce0c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "UniProtKB:Q9UP38"
        },
        "a5bce861dccfa11a30c54790244c4db8240defc7d0cde4fb8efaed723569e7b2": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005654"
        },
        "abfd5f6154f490a80517bf80264f3f31a8bb3f8e12685563826697fb7c7cebd9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005925"
        },
        "b52c609dd769fcf6a6a12fefe3d1a94cebaa3acd0cef98cdb0b15277704332aa": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0045295",
          "object": "NCBIGene:51176"
        },
        "cc1f8ff30c6bb113e8af26fc7121cf41ba33b00be14b6640b0deb4bd911bd70b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051059",
          "object": "GO:0005654"
        },
        "e1a705aca7d1d0bcfa57d3ffefe5baf72d1b1bfb60532b9c1706937638eb73d7": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008144",
          "object": "NCBIGene:6422"
        },
        "fdc3dd1a3a98f79328837aae369e763635912045a5dea2a6fa179eb92aff955e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0005913"
        },
        "3ee56e8eb9d204ee95a2dbf8922eddf142dcca64aad936144bce7072b1f5e817": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005737"
        },
        "7035cbb31dee3df25f5844d34f935080bdef5b99045d0467b51099da888ff0bb": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004725",
          "object": "UniProtKB:P60484"
        },
        "6a6f407850f1e366ad48bcfeff9002eaa996f93662503b125c95496b7ac1f094": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0042995"
        },
        "740388b5437820fff7363c089eaa91632c8e3171fdbc3bbfff5a3017dfd18f31": {
          "predicate": "biolink:part_of",
          "subject": "GO:0045294",
          "object": "GO:0060070"
        },
        "4b629a8ab571393ff0d1caba3b167070f460645ecf7728ea4918b10484e46736": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005901"
        },
        "7d14c50a2b7929519b2d41d40d8f2167647d1011666a5065e49cf21422132746": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070888",
          "object": "UniProtKB:P01106"
        },
        "04af616d0b9b7fcea3dafdb7f397b7a0f2e2315602aff6d32a97da7e546339a1": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0070369"
        },
        "74fc681b1f73554de15a53cf315b6790b8747eddb8434d4dc51bd25c656c70ac": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0016314",
          "object": "UniProtKB:P60484"
        },
        "a2ca2a65c80ae0ba5e61614067b9f21f82b904ddd8662948b15cc33e3124187e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0048471"
        },
        "7b727d4fbc71885b717786ba68b515f1034ecd76e1f361390a8d75418d461369": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0034236",
          "object": "GO:0005654"
        },
        "fb7d1de04e16aed5b66bd3f3240b4897aa43095ca3079b6c76c06e2d72cba027": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0031625",
          "object": "UniProtKB:Q13467"
        },
        "0c1aeb6b09ea1e543c10cb4b443972178f1e7d76a667b5dbb46ddd27c87bcec5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0048471"
        },
        "67d1bdc57526b681395b4fccb9e4a184ff7dcf612ab74c9df984397f3b521aad": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004674",
          "object": "GO:0005737"
        },
        "c672483697df0d078ca2d6b5d6f66551e3ad6bd319e9f4c0facd412cbfb32349": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0016342"
        },
        "de4d26b709338454cce43b8fa491bdb391807ec987889d1d0d41ff0c551caef6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0032993"
        },
        "949abec58c8aabb9a375e6dc39a217a1c63eb96bdc29a5db7d5a086c2fff0eed": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008094",
          "object": "NCBIGene:57680"
        },
        "2c831d18124f6ad3ce0fb8e798c226607ac68b76535503e555103fc6a88517a2": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004197",
          "object": "UBERON:0001062"
        },
        "8f2b461d5151f1f45d2352c076dfa3258e9eb699ce248ce2de6ed7b108da92ae": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051717",
          "object": "GO:0005634"
        },
        "090318194bb8c62d3ce590cf30292a00a8de338539ffb33f6128fc1a48d669d2": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005125",
          "object": "NCBIGene:7476"
        },
        "d89c53ef8869415e5edb747c872ea1abdca89acf6d219c4ff8acd1a9acceb46e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001085",
          "object": "GO:0005886"
        },
        "4b79c53d4199acd4da5403f32ba6054f401e08ddbcb536b31d0a45b8970818be": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042803",
          "object": "UniProtKB:O75581"
        },
        "e99c09f7e20d8a683dcbda13e900e82a97d867349006003140fbefecde9faac9": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003714",
          "object": "ENVO:02500000"
        },
        "00bc0610706b34aed004f980e492fbb26b82b95c3d7e0df487bff3955e5af1e3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070411",
          "object": "NCBIGene:1499"
        },
        "51139637f8a85918b27f9c8ead87d2e8634fb635aae1e3d5bed04eb729c8e11e": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019903",
          "object": "GO:0060070"
        },
        "357f9440fcae13650a668aee5ded272f918c547193ba1d6f12690785425bd47a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003678",
          "object": "GO:0071339"
        },
        "4a08a96fdb2455e6b6878d8e415cf29a531c7f5824abf3ac0b8a21afc1d4bc58": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005041",
          "object": "UBERON:0001062"
        },
        "905c1e35e3b687728ada0347403d831b86fda3ca3ae36cffd210cbb4ab0b6a9f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0016324"
        },
        "27248313c96acc3153fbff041a210e5c1f36bb5cde9314ad5c6e9249122cde89": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019904",
          "object": "GO:0000118"
        },
        "b2cdf15bfa9f2c48654bbc954367e5085c16d27068cc11e3de53d9033f5d6594": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003677",
          "object": "NCBIGene:57680"
        },
        "c4a8b8249b5303fc863a251d28d1c95e5e5835cccfe85a6c59194140cb275364": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003677",
          "object": "UBERON:0001062"
        },
        "d943388a3aa3bcbccdd8b42cc9a4affb26ee7ace8cd244a94af3b6c0bc17da16": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019955",
          "object": "UBERON:0001062"
        },
        "1bcdc8ff3663c8f640436ea490b8f10918d1516799416df502544590cf938620": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003682",
          "object": "GO:0060070"
        },
        "fbbf11f4bf2e661d5f146137742e501cbd126aeb24fdf734863196d6afead2fa": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051800",
          "object": "GO:0005634"
        },
        "cb0c24b8b703219033824534b5fe59fcf19c6abdae9bcb0e909653117e9a9524": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051717",
          "object": "GO:0005737"
        },
        "3faf9aa74f6dbd5237011c26a768c3bedb694d3929de398d5e7a0704854ff3dd": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0010997",
          "object": "GO:0016324"
        },
        "fb54d2aaf91066b822aa7bad2e95d865b4425b6305b900f5f73f7410fcaca232": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042393",
          "object": "UniProtKB:Q9UJU2"
        },
        "22b504a26c0db51c032e37276a77d7d83c33107f057b4f5eda06ee9626051051": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0016314",
          "object": "GO:0005886"
        },
        "16e36f0eb39558857dc14c4070282721155d56b4ba75e52f62dc57c67bce62c5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0034236",
          "object": "GO:0005737"
        },
        "4c7996f419562beef72d9094354f573c9c1f571ee9396837894170811378f958": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0016314",
          "object": "GO:0009898"
        },
        "895a26c7421ecf0ab64b8b380d652acee9a697d4d5bf5878c7ba9db1b0cc71e9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:1990851"
        },
        "c2bfb0544deac15c96cde010aa3c1ac03e410fa2a6e5e37b8da2bb66af57b0c3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008144",
          "object": "GO:0005615"
        },
        "801ecdda80a5ebe95bb2dfe1b068d2da61f21fd9e1acf6bdd4d90b5d5cee5ac6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0005622"
        },
        "50d24d9ebe783fd6b55edd3dc16ce71fcf4669fc9539a93a7e66b7e6a87bf9a5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0032403",
          "object": "GO:0005730"
        },
        "46c7a4022f09c197bd269f8b29720c2c00a66e9fb0e80711e3e99b966c4199c7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0016328"
        },
        "ac45aa2f35985ed10f50656161bbef6be64f98af72dba4b005518fa532134742": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019955",
          "object": "GO:0070062"
        },
        "2635a1caf87c4b95c4526e50bf0c829bde380e0f20141db05b1d35086bdfb083": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003682",
          "object": "UBERON:0001062"
        },
        "6a3c553cc91f1a5178b4eb404a41a9cfbb98562a7204e25880b3edaec86408fe": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0030877"
        },
        "32fac2a476dd9d54632e94f2963fc18ae0ae6e6dad6f21f956a9eed41d2f0ccf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005634"
        },
        "f15ae8c1e61c7aeb45b5031227a7815f034b397a92d421881e3ca9543b9f57bc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0032403",
          "object": "GO:0005654"
        },
        "b1e4d8da2ba2486d7f11e5c6663801dd5fa0dc3514aafb5ef9c963d3c976112f": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "NCBIGene:8324"
        },
        "b3cf87e190015ae8a078861759a1d67a2b7221a65e3ee8f8d48fa45e13a52ce7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070742",
          "object": "GO:0005634"
        },
        "11f64b23e18849508b51ea2184e0368ef54b8d65ad97daca2d366953d1603eee": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0009986"
        },
        "529df873e93ecf940d153e61a828dcebe169fcc594effd8dd616e52e95160455": {
          "predicate": "biolink:part_of",
          "subject": "GO:0042803",
          "object": "ENVO:02500000"
        },
        "987a4ab7ceab1375a95bec3e7ca4fb00b0110105d07bbd446c2d34d049b51eee": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051717",
          "object": "GO:0005886"
        },
        "45f4f40c295baa85da701227041a773ccb5116df922c5b770792f0c7cc7917e5": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0035326",
          "object": "UBERON:0001062"
        },
        "5c6d04fdd371d61ded9b8e963df9a849191af084e4ee52adc0e345ee6cbcd610": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030331",
          "object": "NCBIGene:1499"
        },
        "27fb1c486edfd1e6ebeae258dbfcc596486947b4f25f1b2487055a5eca604089": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0071944"
        },
        "6af3c45c5de81fd532da1ae79cad090e687df8f7bf1b41646645cd73144bfd1b": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019901",
          "object": "ENVO:02500000"
        },
        "8e9d1f5f9a89a0d44d8d967d0272a457235e1d2d24ec30272224c83f78d29832": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0070062"
        },
        "94f6bf1c539b1109b9786974bd86ebd63fa5a8963895b3a849a9d1b0a15d0bea": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0043027",
          "object": "GO:0005634"
        },
        "c3f4ca36e8a005a1ad9e2dc4d38cd617a9884595603fdbd164391f2869489458": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0043234"
        },
        "89af49ce7dc94242ef8a7362c763cef4953b8782025c87fb95bcf483fc94042a": {
          "predicate": "biolink:part_of",
          "subject": "GO:0051717",
          "object": "GO:0060070"
        },
        "69cd8170e2897df1e4c6d14ee575fb4ee4973e8e69c602dcc8733b599930b7bb": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0016323"
        },
        "0734066359e2236d6851d43fd40492075c1b6bb9f0a69f7bdb165afa3e9a75cb": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0000977",
          "object": "GO:0032993"
        },
        "9fed16b52ef325426962f890961da40d4e856bebba710b38524f47e78e3e5bc3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044212",
          "object": "UniProtKB:O60907"
        },
        "bb09a986b1447cf5ae4ede2a1ba95ea30c458c088efa7c6ccf3795d577773df1": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0002039",
          "object": "GO:0030877"
        },
        "9ea6daacf3d959c985499866305f2f5b78ed9c6cfab3afc0fdaf2360e4246084": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004722",
          "object": "GO:0005634"
        },
        "c741d2eb91bfe235bf5af9e35dfc2c7e060909c71b7ebbb1c540d68c22b9ebb4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0043027",
          "object": "GO:0032993"
        },
        "26750428f25d33420b9c9a4331f6395480d1880c9cafa76ff94e20b5f4fd263a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:1990188",
          "object": "UBERON:0001062"
        },
        "84d11a28957ad4151cded54d79f8ffb95a0b1f71e439e916c0283da960ddcf3a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0035064",
          "object": "GO:0071339"
        },
        "84f5db09efd48055bcce65276d25d869d6ce90e83448f17a39ea8b7895c3ec6b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042803",
          "object": "NCBIGene:4040"
        },
        "1fad154dcfc2aedd98bacfc14407f6d8acfa65261279efc78cbb507feaa11390": {
          "predicate": "biolink:part_of",
          "subject": "ENVO:02500000",
          "object": "ENVO:02500000"
        },
        "ef5ef12f317cb42da0953c0321273517140d22b566fbfcbb85b9036b0dc2a704": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0016342"
        },
        "96f66c25ba5fe2a0c319d02b0e4c77eb1436c8c8a6d1aec22ff75a25a9c5c132": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0005634"
        },
        "4abce6fb4b291da616248dfffe3393e41b6fecc3bc65946da25134d9346a79ea": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001085",
          "object": "NCBIGene:2932"
        },
        "b0824144d9c0e9a631eed8e8ab2023712815165f292931450966b9784de8f39d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0051059",
          "object": "NCBIGene:2932"
        },
        "0cd22fbbbe8ed6e922090dfb9c958d2df6baf5d31303abf45f7fa9114772d7bb": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0031410"
        },
        "5353299c85b6b0649837928254931a00a7dbf7610a28b89c6317080434cd4fdf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004197",
          "object": "GO:0005578"
        },
        "3ef1ec8bddc323cf754ad4ce6b24dc24722de55c14c69683b0828a0e95f649f0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051717",
          "object": "GO:0005654"
        },
        "f8d79d488d95d66d28d5e475915a062ad3c47a65b6eaed9b2c7f65c6fc20b615": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0031625",
          "object": "NCBIGene:7855"
        },
        "c840c3f99936d1002606a8d4e2ac4d500b7d9b50196f7ed92b7c50bbdada18b9": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019901",
          "object": "UBERON:0001062"
        },
        "6258c28fa352fb7267ede13be2638f1680b57b5ab906464d768846d1fb6741a1": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0005719"
        },
        "5d9bf75863727ce4aee212a82f0496e9574d218155df762d1820659420d01e82": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0031625",
          "object": "GO:0005813"
        },
        "e577a1a43f1ee87c74ce7e8feb7b679e771b376ec66c7cc6abc9f93efc871b55": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004722",
          "object": "UBERON:0001062"
        },
        "65b4f83c10cc5528867dff5ed1592701120d08227b815f9a6acf638ec0e30a5d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0005925"
        },
        "86d1e466f35c2496afaca47f2faf27272c26638009c6a17644426852b95d8d24": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019534",
          "object": "GO:0005901"
        },
        "6a16eb8bf5072c7dfa8ce30d0909de76d0f73016d9d06da1a90cb32b0df24487": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003682",
          "object": "NCBIGene:57680"
        },
        "b1944c78ddc0d1e197c673fa2cda3e09ac9961b98d486606a50cb2718099f3ff": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070491",
          "object": "NCBIGene:4609"
        },
        "60ea96b03d3124f1b117cdd81a8d0b3cd2cb76e9c74474402cb831e35812655f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0000118"
        },
        "129ab3fd6b694cb85934276883bdc4669a01ecdb444260f2b620c28ff5178205": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0016324"
        },
        "10aab8a1279d9670dfdc9ba0bfda059c3092b48a9f00f377e7abf765fb8f3734": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004197",
          "object": "ENVO:02500000"
        },
        "36a47abc0271df6616b08121e842cddb457bd7a7ad511edeb175b966bc28aa64": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0005813"
        },
        "8aea27fc25b26a2b67d56fe870866eecc51b50f7492c721d9ae9f47ac320a13a": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005109",
          "object": "ENVO:02500000"
        },
        "473dd549e20acce23d6519c7ce729edaa2480398639fbecedf033187d123ab1c": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0016328"
        },
        "336a0fe81500bfbf76f3326d461a337258d6a62b3fe56ebff8decbea2a059019": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0035064",
          "object": "GO:0005634"
        },
        "13338b4f9e10eff41b3af06e2d4d0cc09851c6525cdc1b051b54d446a3056680": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0032993"
        },
        "18e5e02541fa7090f9b2c4002ce0400cf823f513dfa5ad44047c08ad15da1046": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005634"
        },
        "e9a4c2bccaf0e98819593d6667dfc694533cd3812492fe3270e157d3a220d324": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004674",
          "object": "UniProtKB:P49841"
        },
        "4142cf371340446b16834a8257155c35a80d584badb7c3a1f6f7ee18917ab8a0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042393",
          "object": "GO:0005737"
        },
        "fe01864ca02490de8e0b78eeb745f06b62834b513c458f8a18062fbf9b6bc06e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005829"
        },
        "6a0b03e629199a0e889f0fac4112a8732b136c4d17e369308dc20a7186ee7d4e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0005737"
        },
        "86062c588896d2b19e07036d5abbc67273488431778af4b310c32f77dd30c97d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0047485",
          "object": "GO:0005876"
        },
        "7849c606d746ee362186b3c2188c56671f1e847115d867918b78e700dd04cc96": {
          "predicate": "biolink:part_of",
          "subject": "GO:0002020",
          "object": "ENVO:02500000"
        },
        "8b183a80bdfc1739dbd1ecb0a84861a79f006b26b13d582f6ceb7fa455f65e79": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004725",
          "object": "UBERON:0001062"
        },
        "dc4ea7e09bdc456693dd1c9e835afccb2319dcb38d1d576074d0b238c37e6914": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0031012"
        },
        "0fb3bcf020387fc470b1a443d8fe5dbf07e0b929340bc9e5bc1b0c06b4d1451a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0000978",
          "object": "UBERON:0001062"
        },
        "bb6c922e427969822b601c8579dc3f66fa2d64313a7064f4c22a42dbbb2f2c57": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0010997",
          "object": "GO:0005886"
        },
        "72315d8c09a5ad39265aa6c755e0457aec775cbcc98142bb91bd41c402517abf": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "UBERON:0001062"
        },
        "4791bb3b342be5e9795d877c678b711c9a39fa2e53e2c289a09b72f164e2cec4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0070062"
        },
        "3f5bafad4d77dac9b2d5a936b7ec610136e1d9239a4b1959d4d36066ed628d04": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:6591"
        },
        "d381f4d7015c7d5b57b7ae76f9d585955a5e3f0fa68417a54129898095309915": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042813",
          "object": "UniProtKB:Q9UP38"
        },
        "4b37543e8c8b6d1c8df36d65507bae14f3a8fb51a11929fbbcf325cf14d594a3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "BFO:0000040"
        },
        "984e3c006c0cc1dd204b6c92f60b0c6c72236c15e63908af34ac266fd282b2eb": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005829"
        },
        "bfd64e0a6da356632484c1a0b12c63b37ef0a11afbcb38386f131c49d5c5f23b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0048471"
        },
        "018e7dc51761b41889065549cb97ccaf26e84f9073b80164a174c7b7279467cb": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:4693"
        },
        "85d543b7816c2ed21addf215e01cb46c5048ab6e66db99c5edca49ee08a52430": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051800",
          "object": "GO:0009898"
        },
        "f06910144dffa07106cfc8257cdfe3aacaf60bd73509f5f2a90b31cd1a31a6b2": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0031410"
        },
        "9fc56e71cdc53ee63967224c501a792f8f5d1c85f763cd1ef0a013ce3f7dde86": {
          "predicate": "biolink:part_of",
          "subject": "GO:0047485",
          "object": "ENVO:02500000"
        },
        "3ee2c5aa4e01ae549c2ee0be263ad3aa87c0c2b32dad18a67ce4ec47b4113aff": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001078",
          "object": "ENVO:02500000"
        },
        "710ea456775c1aeab84d53d5147f108d126ce36c184e91e28b1285049f959e52": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004722",
          "object": "ENVO:02500000"
        },
        "4983981df9e820ab67c1204e237265e9a6caeb24c75f114d5a4a949594d8b119": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030284",
          "object": "NCBIGene:51176"
        },
        "d7a6bc23e5b9e5f265fa95aea151c327272b2acf8fe37cf1a7dce774c409da8e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0070062"
        },
        "d4d84c6782c914f31f11668c941ea6f01d9d781b768496a2e023df08f9fbff4b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0005913"
        },
        "8bb38beb0293dcdb37a19de99a259dadfe23c93c5a8dbe4a7a3ab818fab062c9": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0035326",
          "object": "UniProtKB:Q9UJU2"
        },
        "f9c0af163231630b9310366948b34f2ad5c8269b3d7b197353dfd80d0807be35": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0005886"
        },
        "ef59428deb3702de2ec6d44fd3a52968df2f58140d90b0197ac14eb35719b2b7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0032993"
        },
        "09d00825234ac2c8f054a42ec558e25d392b8b0f36fd57fd06bbd7e0a8c3eb1c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001228",
          "object": "UniProtKB:Q9UJU2"
        },
        "fa885c2dd938e69ac1c53cb797c1dc6fbd57b1922c6c43153f5b19fc0c074fc9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008144",
          "object": "GO:0005829"
        },
        "ccf88201031606ea93d6ef0ca64a329b1a551c3b06d8690e8b87c69c86fe1b1c": {
          "predicate": "biolink:part_of",
          "subject": "GO:0043027",
          "object": "ENVO:02500000"
        },
        "9bc5d649a2b2e5cda471d6280d775305b701ea35c9588ec9b342f2979aae9176": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001077",
          "object": "BFO:0000040"
        },
        "c9062a7f1a340420ee776919b770d752d41c1e215402d6ac622b569c403964a3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0047485",
          "object": "UniProtKB:Q9BZK7"
        },
        "60a6579f51106bc01fadcc76ecef6ad3d35441ba18c7f71e3993dc2bc3f526e6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0005813"
        },
        "8a814889a60271a5ae5a05306cef30ca9ed25ec7100c159be215ecff0d459494": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042803",
          "object": "UniProtKB:Q9ULV1"
        },
        "2c51eb28ed69d7be6bb91cac00a27456838c9dff1be78d71473911289d2528b3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019534",
          "object": "UniProtKB:O75581"
        },
        "bfa0d2a0e7a19e1b3059bf468125545a28324e4164f6050c6a0f6364ee64ad5b": {
          "predicate": "biolink:part_of",
          "subject": "GO:1904928",
          "object": "GO:0060070"
        },
        "10171fa797e090ee34d4d45cad11195d66c89c51942dd030d3b81f20abbdf56c": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019534",
          "object": "ENVO:02500000"
        },
        "e510a90b7f99f1b5fd9e75f7d5be56ecdf9e2f5d4a7a09ecb19b0e415f62400d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0005737"
        },
        "c0c761c417a4f64d1c0d2bb445a90d664c13933a6e6d193ae6d41359c841d6ab": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019901",
          "object": "GO:0009986"
        },
        "84ce55def4b7f1da73ea0303321433ad2507be8f99ec8f116690efc7fbbbf277": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001077",
          "object": "ENVO:02500000"
        },
        "e171aa29fba13ab2da88a716e223d7211a5c9b216e57b7c03c4c8d3fec9620f1": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:Q8N474"
        },
        "1c1f9cc613f253fd078e4d2761c8bd8ff5e8f532c5e0a7eeb52bd5bfcbf81c0e": {
          "predicate": "biolink:part_of",
          "subject": "GO:0017147",
          "object": "ENVO:02500000"
        },
        "cf39125b96176046bb47e803b61b52387762b3326200f3ef452f2a77727185f0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0050321",
          "object": "GO:0005654"
        },
        "2b7ef8556dc828669c79f1578f1f70be941ce7b6a86dfc5c160575d747e82dfa": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0047485",
          "object": "UBERON:0001062"
        },
        "1d6ed18516e9d7ad6e6de78d01ff508754e1d6443103d826a0277f9185dbcb79": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "NCBIGene:8325"
        },
        "96ac043088b78d5345e11e75b5650260caf78f14c7eed47a5759e7b95431e718": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042393",
          "object": "UBERON:0001062"
        },
        "1f18fb17986b70261d53600d685cd76585015307d3c98322f12cbf1657827bbe": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042813",
          "object": "GO:0005925"
        },
        "634dc0e1b94fef6d421f6421f869b1f2694a312bce6b2d7559171e7e03b7022a": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001102",
          "object": "GO:0060070"
        },
        "f934072216cea99e0736f4ac8ae3b1f7cc655841e40ac6d712427dcef8b0214e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0043565",
          "object": "NCBIGene:6591"
        },
        "a3485ca9ea10335f26933a6c3364b8c1c825ea791e2b3f672d5cd45fa1b4b0b4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0016323"
        },
        "fe134e054824c4c7bcd93e2da95b1ae198cd2056fe3c3a958b660f6ba0d37798": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005615"
        },
        "3a104bcbd55e42d2139730a60e5206d864e7625f1d58ac124ba5e1b3910d9cda": {
          "predicate": "biolink:part_of",
          "subject": "GO:0051717",
          "object": "ENVO:02500000"
        },
        "e55404ccfd92d1ca2d42000738b66379a7536d2f23f9b54088411dfac6bd9f0c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "UniProtKB:Q8N474"
        },
        "9168753259bd9ff2b8bb6b911679d397c8e8ac30dc5425a40476a94cf79e6b28": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003714",
          "object": "GO:0017053"
        },
        "c6f1bc57ed42a254e454fa7e43b3e59fe75780303a6c3e6b38e3201cb2b9a61c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070742",
          "object": "NCBIGene:51176"
        },
        "de56199e30007c20d2844fbf88f39fb9a7d02e3c2d7b40677b5028fa71d468df": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0010997",
          "object": "GO:0009898"
        },
        "8f70ca26386fa1b2e2ab607a82e5926c2976e3cc65e2196bec237eea9efd5581": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:8321"
        },
        "6ae0482bdc640d9e214ff74666ccd0ab0d99c15f6d80957e08d5b5419a7e8e40": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005578"
        },
        "ee6e9d404f6c9a5bf98a161f4bd6585a2c081e2e663832be13c9801b85f202a9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070742",
          "object": "GO:0005667"
        },
        "655b60d7a6eebb00f7d3595fa659e03026822d96ef56b611345069b658165566": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070411",
          "object": "ENVO:02500000"
        },
        "f9f733e07f2b8f3c528e17d8bc7d961f186737b06947cec3edb5fd02250ce723": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051059",
          "object": "GO:0005886"
        },
        "211607afaa6ed55d4aa77effdd9a9d369d7b11f384211580eef7ed607e776084": {
          "predicate": "biolink:part_of",
          "subject": "GO:0030331",
          "object": "ENVO:02500000"
        },
        "b21923432377cc6569c3829c25c8ad5951e9468f292afb8d94690de92a96e2e8": {
          "predicate": "biolink:part_of",
          "subject": "GO:0042803",
          "object": "GO:0060070"
        },
        "f008cc9fda5a9cbb5066dd4f13894ee739a01d68a6134c36bd00741ac9a2e08a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0005634"
        },
        "e2028c35be8acfa2a50d8308d0bb19816858290ae690ae0987a27edb4ddd0ce8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0016342"
        },
        "2024a2607a563936a46bfb10f8384b5d5eba600caba21f181959b464999d8c0a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019901",
          "object": "UniProtKB:Q13467"
        },
        "92aac5516e48cb887913cd5e9693a09b7e801e2373d3fa9d32effd6e90c3e2d5": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044212",
          "object": "UniProtKB:P04628"
        },
        "1cabda2da85b85bc14e9343a6cf7126feed376df22079ddc3ab66adcb4cde679": {
          "predicate": "biolink:part_of",
          "subject": "GO:0035064",
          "object": "GO:0060070"
        },
        "631112d787dbd5b127dd6267ea8350ed2b04e1ed78ac8a371f57a03aecfbadcc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070491",
          "object": "GO:0005730"
        },
        "ca2e9c6799814d0949ce1a88f3ccd292a47826944fac2084f2b7514f6d98acd1": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008094",
          "object": "UniProtKB:Q9HCK8"
        },
        "f0a0db9ce93b7f0a7dbe9bb1c7feef30afb22f699a3de18a2c04e64a8155bdf3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0005925"
        },
        "64363fdaed59cca2307f70aa434a368bec281d6b0d3f64e698d38a5d51c605df": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "UBERON:0001062"
        },
        "3c7d1c568572cc29a330ea7a9f4668712639902e5f1fb3d9db6e226a980deb28": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0034236",
          "object": "GO:0005634"
        },
        "5f158fab1c4b900bd2bd3574889b2d6a0b0b352b62b2c5bee4f55de8b640ddcd": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051800",
          "object": "GO:0005737"
        },
        "70aa142984a29e7d194b90a574ef6445f806d4b7af479df83e3c74fe7a2512e4": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0031625",
          "object": "NCBIGene:2932"
        },
        "26904977acf0105b93afdde413390be39e976525ed6dc9f367267703f9b2399d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0071944"
        },
        "918ae1abd503517b6fcbe3cb920304bbf7d014bd93d170af28b9f49437a6e624": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019899",
          "object": "UBERON:0001062"
        },
        "30e4cba56ce61581dd9ddfb7fd5cdf93f439cf179573f1cce76e13c81bfa4b38": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0032993"
        },
        "085e42077c8dd106358a6ab30d7c686af4a6f0f3df0931800984f592bddcc9f2": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044325",
          "object": "NCBIGene:1499"
        },
        "cb9307fd32762c76bde3194a3630049acc71b2f8ed53a234ffcc2302630b2f45": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004722",
          "object": "NCBIGene:5728"
        },
        "dbc3dd9c9e2ca8648527e8c29d40dfeac40c421d59ee1759675c62d18e924cd2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0009986"
        },
        "78d22b04adb955d1e1a809077e36a6f37334f0c357231d7f5c19ab25047882dd": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005913"
        },
        "d33102d05e9df9994553a83dd6ee5951c0bf5b14aa4a262b0aad0e6e46e60ddc": {
          "predicate": "biolink:part_of",
          "subject": "GO:0045295",
          "object": "ENVO:02500000"
        },
        "db8b0a45c036d8fd3377b4d2b9fe22b4b21e41a6092d778231980f43f454ad0b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0035064",
          "object": "UniProtKB:Q9HCK8"
        },
        "02c52f612f601d6f1c99b309e1153e1ee118aad6d167ac00303374ae39d5381e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0045295",
          "object": "UBERON:0001062"
        },
        "f28d181881296bb357cb5ea41d988369b0303b1372bcf4dd3816bc71cb84f017": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0016314",
          "object": "NCBIGene:5728"
        },
        "b5544bd908c5bd04e2e317f7cb0bb0ee24b5922c90b2be3287cc5a4a2cee7de4": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0043565",
          "object": "UniProtKB:O43623"
        },
        "aa87de84758797e95b8630674d78163e2aadf83c73d126058040c4b55fab83ad": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0050321",
          "object": "GO:0005813"
        },
        "40d8adea1c8bc7d187d8551ea6cc75b7a639da7a6440992e8a23c36cad188112": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001085",
          "object": "GO:0005634"
        },
        "bfc8f5b86b27fef703a6225b21910b23cdd4e2d40e83009c42e2d56de97af9d3": {
          "predicate": "biolink:part_of",
          "subject": "GO:0010997",
          "object": "GO:0060070"
        },
        "a0e6cefd03ebd046259ba93840a3667b20891e6ea8c5b0fc50762328124629a7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0030426"
        },
        "0795609a36d0180da90f1b4bbf29bd93414f54246d9f0c95d1d2364e5a1f7301": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0016328"
        },
        "50a15c95f92aa788e54f610f31ce6e4bec32e915a7ae4c705cfd2671d5193d1c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0005876"
        },
        "973f9582e35d5f2771fde4e6060dca99e0294139bace168cd2fffc2c2e5ddc62": {
          "predicate": "biolink:part_of",
          "subject": "GO:0010997",
          "object": "ENVO:02500000"
        },
        "6006a74376d00e1e7dbffd03b51d3928f9fb8bbd3a82690fd4faaf130ddbf4c9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "BFO:0000040"
        },
        "2e794422f18f0a180eb870f5f93cbe15680fa75bb01484dddb9a61f53d789130": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0032993"
        },
        "f884a80ad6560559986a076e5928d1718954d7a2c4f0609bf11da8bb79bae556": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070016",
          "object": "ENVO:02500000"
        },
        "d6f3e4925648b95da3a91a13df3ad75df01b3cb617536dc02fc55a3c9d268c1d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1904928",
          "object": "GO:0031410"
        },
        "5aacef37ffa0cd1dd0105a913a78632b196dfb3d0cc48d1a5df2ed2aca411ea5": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0030877"
        },
        "99d30bc2c15ec7f6934901d3d5091de74e27905cf77c3a2b2d57329c25f6dd15": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005901"
        },
        "e995835e7050b6271f2b12a6e9fd2fbc1310e4cba3002e0425e77fa8c8455c6d": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:1499"
        },
        "cddb1fdf9fa8c93746b716e165b28dc187fd5b2a8d1a1ef0d0b2f73e12ac96c4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0005925"
        },
        "fbf9fa7c316f224e83f370900dae4af6c0f70e88bc57bb7d22024787b75eeeff": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019904",
          "object": "NCBIGene:6907"
        },
        "00008e7a75c50b0f687c646ed2b3ba6cb2a6e622b8016f6c5572e2084acf0106": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004438",
          "object": "GO:0005634"
        },
        "bdeb9703cbf961a35fdeceaa907743c1bb5ee799e01258c2ba68662e411a5bc9": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:57680"
        },
        "40b2d1bd8d326322653ca40e183567558cad2f36530ababa275c50e4f0ca6c14": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019534",
          "object": "UBERON:0001062"
        },
        "8377bbadf6df9c6271837b9c406f38518c3ef5d4dc65601637fed883acb7436b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "UniProtKB:Q9H461"
        },
        "e3c630676e3c1442ff034ae565c9d0f812a8596d9e5a99daa1372995eeb4e275": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0071339"
        },
        "7918e605cc2dcd5c119ebd25b9be20e324b999cccc025668f28efe6d85168ace": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0005813"
        },
        "f8c801a24a3a1b2a026b49df36a44ed0d088ce39657fc0487673c1afe50e83e6": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0045296",
          "object": "UniProtKB:P35222"
        },
        "2e2e88a49b4e10e401e1ef9dd56aa1c246fe0d6f7725b7de19337a26b0f07920": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001078",
          "object": "UniProtKB:O43623"
        },
        "802a730ba6f91aef6a94e834fedd2cfabc6afbf7201a6c6b9ce99902ead2be85": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0005719"
        },
        "b5efe6d7ddbb6a4c464fb4a00ba65cc0dda0600817269c09da5184325e959f1c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005813"
        },
        "1171a5d58cce48335bd5ce5d2186c44eb95114ef232acce99259bc587846a8fb": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0043565",
          "object": "BFO:0000040"
        },
        "a223600cfdcf7ea74cdc95f75806446740cfa7c26642f7c56244c763b5aa8da6": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004725",
          "object": "GO:0060070"
        },
        "96120cd3ab89d1232aa0238681ae02f65be82f31c6d10afbdd3573245c376f8c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0005886"
        },
        "20d0ea10e28addc9014d2dfdd748179472a00471b691a60bc0492dd706d8c068": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "NCBIGene:79718"
        },
        "6bfbbf18506c602aa9e455666b6238cbcc772a083a2e0006d8708edf309acfbb": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0005813"
        },
        "f51d43a30cdca7128d1e2744914fe6e6402ebe771acb2e99ec8a8d6bf806805c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005524",
          "object": "GO:0071339"
        },
        "a4a40698ef61c86af601609510d60b08ed97f37c49e2ab8e0fe6eeb98727a371": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0034236",
          "object": "GO:0030877"
        },
        "35592e39c6281fa0753a2fed83d95e97ac0177050ee8c5c49fb33f4a75c111d3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070412",
          "object": "UniProtKB:P35222"
        },
        "2f62c112abd1cae6eecbe4421f0ff1297237946e726b1909505c9eb4a6ea2d05": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0016328"
        },
        "9e64980996548bf22cefa8c28b7663541be2e00b5d1eecb96c3512012d9ad2f0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004438",
          "object": "GO:0009898"
        },
        "a385c99eb543a7f48850e7a187363a842200a02ba8018a38cef3f57359315cc8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0071944"
        },
        "ce766ca5d37249a0a08e22c3293457be9af14853db2598c3e6bd107c6e6718ee": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1904928",
          "object": "GO:0009986"
        },
        "4c360f9258709445abe5fae6c88ff6c3c83085f85dc9282a09661ebd7cc069a6": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004197",
          "object": "GO:0060070"
        },
        "dd21f16aa36f394fc3fd5f2dd34d068f1c45dd9ecfe3af525ff6315be0693373": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0005737"
        },
        "6e3551183c17f3eb681d2f4ce5faa955274e1631596ccd963dd6a41da98e91ac": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0031625",
          "object": "GO:0070062"
        },
        "6c0da22f68593e5759b72ad8384235e7f1d2c2b4811b397513e119df6ac49800": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0030877"
        },
        "e3303fe1bf6dde53cac0d471f5f1c1cf726bf5b5236a0ae12da59e33a73b347a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "NCBIGene:8321"
        },
        "05af14110d3510d227da69069136006209ba49bf8c20b6b622da71bbaca445d3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005938"
        },
        "4c3b5405a89a60ab0df123946d7b7172bdc20197894a6c2fb770cd7e3f21cdc4": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008022",
          "object": "UniProtKB:P35222"
        },
        "b3384f42297f51c6edec12933522c745c100cc3092111df513d1926cb8b3c7bf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0005719"
        },
        "9dfff2ac1c10e0d206aed0508f7e7a966919db80968d7f2baa23aeadd71e1cbc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0048471"
        },
        "540d5296632b358308a0d1bdff2a2d9ac8e65e3eae9d696c8a4c0f850f6a02d8": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003714",
          "object": "UniProtKB:Q9BZK7"
        },
        "aac4e1e58adc87bda3a26dcb6dcb3b7a6ecadcd0fb062b8b745929b2307d0a46": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0017053"
        },
        "0aecdfff4f849194a3c1315ac12780f99acd3ec11fc1e654930c085c5d0ca6ca": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005041",
          "object": "GO:0031410"
        },
        "2f139a7fd883dd371e0f8332fc20238170bf5512f35dfc24080e6abec03bb5b2": {
          "predicate": "biolink:part_of",
          "subject": "GO:0031625",
          "object": "ENVO:02500000"
        },
        "92f6623a1688d0decd2f8144c577189eb82202d584390a99c08bf61f1bd7b4e5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005829"
        },
        "92ef9a19c6a85f578aa6a062ae6c8ffc3db1204d529b01001004b5e328594c94": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005901"
        },
        "c82d6ced3cae0e99b51bff9dfa301f5de56156dee6a149e9f416c75db10cbda0": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008013",
          "object": "ENVO:02500000"
        },
        "4efabb47f0d763451246d18702c2c83a515492ff2ebb02ea6a256680315a1b9d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0048018",
          "object": "UniProtKB:O00755"
        },
        "c26a1f7d06634d4e0edc9eb7c762483779299593f08c4d27859eae17b5ab5f02": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0048018",
          "object": "UniProtKB:P56704"
        },
        "42e1c6f857e4e2d6fae93d6448cb614827d706db604bde70548d73979886fec3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0005737"
        },
        "5c13776773f7d75bc651e68f2195bce30539d869d98fb811f18fa3124687cd79": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0048471"
        },
        "740846a7345873d69152d84a08d80137d988e1a14f234d0edd0fa5ea273077f8": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "UniProtKB:O75084"
        },
        "26e27e93e4758b5da1429581d00e290d0ef5976472323d67b7590fa3b6dfdef8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0005938"
        },
        "7f1129ef4a0d5cec6978093e6984a2e8d67f44785dd692d276763ba0f078a36c": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003714",
          "object": "GO:0060070"
        },
        "1cba375432713a89d2d2501ee8a124b3bd5050d2386301acec14f6fd8e70bbb0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0046982",
          "object": "GO:0070062"
        },
        "c84b119ca4784828438422cae6a180989790d772257e03c491e90ffa7450483c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:0005886"
        },
        "3f0c1d45c4721fc05cf0b7d10be95f86e35a6966013e0c4ca83b1f12fd764d23": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004725",
          "object": "UniProtKB:Q92729"
        },
        "923c6c4135f45cb83f5c8a175ad3e8985edb5f0f4d7b424ef00e681dbca2a009": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005634"
        },
        "6fda98863341e5355bb0043cc7100becd850fcae2d3e9587ad2c6ec7a0a79210": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0002020",
          "object": "UniProtKB:Q92997"
        },
        "df2b57ab1361969f5e26937d7f637ec2be1399c13b18f7c3722e76f6b0f8d8b2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005667"
        },
        "ee2f1a7a00807c6e5e03377e4b79d7b5a5bbb198d825243b9a06f78f9dbb9789": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008134",
          "object": "GO:0005876"
        },
        "019a8f98e4a0f536b06d60dab9960036d7c6d0ef4bd32b1409bfa480fe46cba3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003713",
          "object": "NCBIGene:1499"
        },
        "c2ef31264673fbb4de5bf1cd2be1a6d151754d232cf75faa541c9eee6a55a572": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:2932"
        },
        "b9c82415917a719b16cffdc5af5ac00ab7c26faf10f7653917d41feb0aaa2265": {
          "predicate": "biolink:part_of",
          "subject": "GO:0042802",
          "object": "ENVO:02500000"
        },
        "ed73c9b600516b47663fa71c3fec4e90cd61da9cc404353b46a9add8ae110c7c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0030877"
        },
        "8720c0215dc95397971e7c35845e2ce1fc1637904b8c841371d9fc21b233b8d4": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070491",
          "object": "GO:0060070"
        },
        "b1c898880a6e3f9222912c166c5752b4f7f391b3c7a9ba6fb2da9d871d57a46b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001077",
          "object": "GO:0005730"
        },
        "d5fd26f148ad66607765a7d17c9f3b70a9cdcadba03239c7203ead3976b67a7a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0048471"
        },
        "d50bd4ae528172d1ae9964ccf8cdb53c7e46c3132d4a97e573c5591ab5e0a48f": {
          "predicate": "biolink:part_of",
          "subject": "GO:0032403",
          "object": "GO:0060070"
        },
        "73a86496651d3acce0274744f5640e8dda6e3a575d96a7e55f8b9f71e5530352": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0046982",
          "object": "UBERON:0001062"
        },
        "be065e4be18fbf7e5ea80d562ac66a4af3f6f5fb4c8fe142da09a9fd01d2c451": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005925"
        },
        "cd2f99149c4d3aa2a1cb65451ea2f0fc4084fe085218632205fd5ac4e9066451": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0035326",
          "object": "GO:0005737"
        },
        "54fe79626424b93c8f2b60f32c55c9cb2046f1a45ba4313c7c1b5e979077f3fa": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070016",
          "object": "UBERON:0001062"
        },
        "141c365dbaae8a822ede37a046ca2391744c37c3d7b19b77fa67a71d7bf09da9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0016314",
          "object": "GO:0016324"
        },
        "a198e8a790ad9cc3b8ca99d53757776f1ab46ac2171555d7660e869e8f086665": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005886"
        },
        "94f955c3f6dd231bdc01db80c0d5113a2a2ab6f7102fda1034816733c5676726": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0032993"
        },
        "b342181210a02ebb6ca388ed2ed0e041c3e81da693de236c383e0cadc8944fd4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0005938"
        },
        "742206ce0d2217eddb48ade9522e63cc27bcd11c46a51b86e3769b947175f9e5": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004438",
          "object": "GO:0060070"
        },
        "e49757f7e33ec9ee58525fcbdbeb14e5f1cf298aca611377b44b2febbe0f23d1": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005524",
          "object": "NCBIGene:57680"
        },
        "e8f235be30eb9feb8ce70bb5d0dfea1ba3d8ba72954a60c4673acdac3e890fc1": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0070062"
        },
        "4272d673e3df9e67814a4b786a6d0e25507dd2e8e0ae78629516fcc7c41455e8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005524",
          "object": "GO:0005634"
        },
        "e032a9c423f187efa0721eebcead1c1073a1bbc93ae5b8ef9133250fe708bae9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005041",
          "object": "GO:0005794"
        },
        "4657d5dbbf6c091104b0db29340e34a2c960344861c3d52a829ae1e7f5ac2626": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005041",
          "object": "GO:0005901"
        },
        "932196a359b464eced5faa6ae3d1025ae58c6015a2357aecb429115d4a37e1cf": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0034236",
          "object": "UniProtKB:P49841"
        },
        "87e4eac16086b8cb01335035b4a8add9a73ccf1618cc0cf2a17243027f9f5fc8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:0005901"
        },
        "7e704ef622a6e6e18f81c21fd437eedd682a83d5d072445115e6a00bfcb5a8cc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0070062"
        },
        "bddc2ad60424e9a14adf0c49e1031a265e72b2ce92ec8c50e63a118d1f00abbc": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:1855"
        },
        "0cdf89ef6f8272645b7e4e373401a6bca1eece433bfd66ae88b83294b6fa7906": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003713",
          "object": "GO:0060070"
        },
        "31fbaf9047a6b22b4bf63bb1b548fc4aaad24b8c6c524becf9f0755c072e0bcf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0005913"
        },
        "090c9f37c61631934457d6f1e4134f61a6b2c8128e56e1564077eb1ecf235078": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "UniProtKB:O75084"
        },
        "e313916db52b42481e6666061a1867c8cb3ab363b2b98bc2a1c4fe524e2072b3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004674",
          "object": "NCBIGene:2932"
        },
        "87a152fea6bb4619ac4b43a6495faa85078908550375a76151f68e9cf0af318c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "NCBIGene:2932"
        },
        "cdc120e42e3135bf8086b7ffc91db06688e0c8db02b4ef4d443b7130ad48411a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004722",
          "object": "GO:0042995"
        },
        "32f49ca04d7a986a3b370c35da4d61c973447dc98ce09662cca7379ccb131933": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UBERON:0001062"
        },
        "a8090dd56d575495260b9761173b92142a2e4fce9738624db8e53566120fb08e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0005615"
        },
        "5cdc5742d4bc206a5a93757b72504034d4c2f60ddf306ab1feaa9a71eecfff6c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0034236",
          "object": "UBERON:0001062"
        },
        "cce2948cb9e1ead490823fe452f1780c50894eae85c23a137ddf9cb3051252d7": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:O60907"
        },
        "a0c686558745a8aac28d6f23aefb6f61709f104476706834f27a265f79c121a6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0005737"
        },
        "f3156013323fa5bb895a63bfc23001c91e1886c4805f45fbbf7201b36009fa91": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045295",
          "object": "GO:0005667"
        },
        "6531835e491af7c664b9bf2928fb056f04a77f92de7c030ce6bd1a38d7ff18aa": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001085",
          "object": "GO:0005813"
        },
        "b3b2112bcbf2ede79146f2513f5dc79ba093481568008127479c43c0ae07b3c3": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004725",
          "object": "ENVO:02500000"
        },
        "2c29b37baa11380089919d01dcd84fbff37a1b7c59415709a29ad7c5b0d5747b": {
          "predicate": "biolink:part_of",
          "subject": "GO:0051800",
          "object": "ENVO:02500000"
        },
        "07106f6418d30d8a80e77af8a4729a226baa60d486eba3c447e7c72e1f4d9ab3": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008144",
          "object": "ENVO:02500000"
        },
        "49f232fe270fe3b063e37cbaad05856ebdac852fed6b8ed94f0397545a2f0844": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005886"
        },
        "8d441a4ae7a1948c2764916e88e52d4c2069adea9bd2a86b083eb9c17e1c6bd5": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004438",
          "object": "NCBIGene:5728"
        },
        "51c9b294c6570d95464f327c346d920866e65543e3e5c82b31fed3a4cfa2a97e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042813",
          "object": "UniProtKB:Q9ULV1"
        },
        "d823fe21ebd26f8b26813fb54a0f7339e0c01440eba38543b38db57d76856b0c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004725",
          "object": "NCBIGene:10076"
        },
        "387d7cc146d068a5991d3e34e563975a077ec20ba922a3b172fc073f1d26d35a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0005813"
        },
        "b3e1b2b35df7059268263008e5558983ad4c13dc3959dd78e684139fb161a68e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005524",
          "object": "UniProtKB:Q9HCK8"
        },
        "ecfb7bb47d88a8c5592602babdccecb7101afc5466ffbc4074fdfa4838d9a9bd": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005125",
          "object": "GO:0005737"
        },
        "6a8f859042f33e89bef8832998a312c078f58487ef675bfe8393304946b5548c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004725",
          "object": "GO:0042995"
        },
        "291b30ee1f92d0d7cc85fd4170e168d71d7c03867d5e6457c2fec834d49ed0b0": {
          "predicate": "biolink:part_of",
          "subject": "GO:0048018",
          "object": "GO:0060070"
        },
        "7d963bdab458bda382d2c606faf86f4201a4e407dcf71ea436d61a36b5d95904": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "NCBIGene:1857"
        },
        "bc3a34ea167d99c6c265716cfc8201dcb3f64ef7bda2cd5517c4eebdf516ee65": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0005719"
        },
        "627f028a9b2e9f62f712593e7b6266b1d0bbb62292b916799f82a12f43910890": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051717",
          "object": "GO:0009898"
        },
        "0e23bd2fad483495c934c384ddff2c3dbb089024e80ca01e1518f45121c3314f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:0031012"
        },
        "74e3bbc7c86ee6c17ae9da6a924102e908dd064341ef5c224514a58c720fd722": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0031625",
          "object": "NCBIGene:8322"
        },
        "c60aaf642a9fe02ca8ad36390dd24e25f6a651c7a67a35e4cb48ad645a596693": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:8324"
        },
        "b4dd29cfc1a6b5bf4b9ee4135ce4b1e7330a7ed61d032bbaea77c91fd25b0b61": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005813"
        },
        "4002103cd1ab2a6d791d7fd0a038941bc7df5df3109d8f5f4eb2c995351e08bc": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005794"
        },
        "2e7e83fd489a2b1a793817a5610589dc802253cad0becc4174775ef8b9e6cc2f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0016314",
          "object": "GO:0005654"
        },
        "07231617186b511b1d656a1f31a1ba9dc9bf5e8d7961f23cfe5ec84f45d6c073": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "UniProtKB:Q9UJU2"
        },
        "f4391cae7910b069b6666f5e3c41e44c0b1410c1b6cefc9490b2b884f8b01ae4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0002039",
          "object": "GO:0005634"
        },
        "a293268114959f6e2610eb1c1c1059f76495154be4cf2d769ccc07db0266a5b6": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044325",
          "object": "UBERON:0001062"
        },
        "242166affbdf5b0286dc0c873be8a422ae3335c8530a3a55b1e51928cf9ab76c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0031625",
          "object": "UBERON:0001062"
        },
        "dbeb1b87c1ecce9ddfc46a1d3d52d0519841e82c902385516b9a99b5433457cc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005876"
        },
        "f99a7b50536618365b0138c4f79344f774bd089ba22ac2ea587293bc78f5ba09": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0046982",
          "object": "UniProtKB:Q9ULV1"
        },
        "769671ed0e6281596976d8d2e965a529ffea38fca3e5ebdd2c7e4ae67e0ba44c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004722",
          "object": "GO:0005737"
        },
        "16e7244fb28323d9ecd2cc494ab7c70291858b32ee4a0b563373164b2f253f2c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "NCBIGene:10076"
        },
        "ff1c0638df8bb6f72d36d7a8498ac6f74de3b05fc115cc9c194a94384477604d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070491",
          "object": "GO:0005654"
        },
        "d792420049f7a375947b275ab4e2b49eb3a1ed3a83cfb8f1c9874d3efe3595e2": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070016",
          "object": "UniProtKB:Q9UJU2"
        },
        "3be39315d4f58c8d3b863f116c0874be1b559a74a1ada690939c02e29c4b130a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019904",
          "object": "GO:0017053"
        },
        "a3affe8e34366b95e2b2b84d8d6d9b7de992d1313b5e584bcaf3e3937a8da532": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0032993"
        },
        "c24db847fd20d3b2dd396f63f28468cc7565e1216df22207c65af04de3355f25": {
          "predicate": "biolink:part_of",
          "subject": "GO:0031625",
          "object": "GO:0060070"
        },
        "07fdd1e6a46d0fe6f164c1a12e8caa4c552419a625d1fb1d8de5d52a35c235d8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019901",
          "object": "GO:0030426"
        },
        "7e5224041405a99256c1bbd9c88be34050f06598ed313bb3d01a01365cb8b162": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003714",
          "object": "UniProtKB:O60907"
        },
        "a4385c3c3e5e8da681e93b29ac451cd1c50f542bd9f8980eff6ec471345baef6": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004725",
          "object": "NCBIGene:5728"
        },
        "2367d04041f03ea1b14ddb0f0e756143718ae6131be042e21328c6cb6e489315": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008094",
          "object": "GO:0071339"
        },
        "47257acfd023ddc1ce3727d7b6d0b580d66637b9206148317d33c7a18a74b283": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "UniProtKB:O75581"
        },
        "5b2d3ee8552f83ed77c65e63d429310c58ff9c25871edda6716800ec54eae17f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0005737"
        },
        "afabdb7d04d50747dc77e5dc22248d0f2bec94f1e74ef9be2612f5b87ac5f709": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0016342"
        },
        "1b43f991c5443364c60d331712ce459838ccb06d9924f3c605620428b76492ca": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0016342"
        },
        "62f41fe7b751e48c715d94889eb202e2cc382eee47ab8a55746a368c0f5a9659": {
          "predicate": "biolink:part_of",
          "subject": "GO:1990188",
          "object": "ENVO:02500000"
        },
        "c39ebbc6fdd80ec4d8f4a54593923aba5336d9776f992e025d33c3350bd8d6d8": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005125",
          "object": "ENVO:02500000"
        },
        "b460ebab4197a5febbe5e1cb21574991b8d517b12956eceb78526209981c13b2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070491",
          "object": "BFO:0000040"
        },
        "6fdc51349cd40bb329f504518d07e65dd559d41cc9962dc070e954674d87b54c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042813",
          "object": "GO:0070062"
        },
        "c8907b41cfe58ae723e3cdbaeae992cf88d5ffb76a68a9f1aab3f6e93e7b47ac": {
          "predicate": "biolink:part_of",
          "subject": "GO:0000977",
          "object": "ENVO:02500000"
        },
        "4431d28157e3abd78e91fb1fd2328cc3207499a8774b1fb59e3b1d4729d36ac6": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0047485",
          "object": "NCBIGene:79718"
        },
        "6e7492bc8acf6793074caa212673e4bb5da3833823a1f8cd95705718807f1151": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:0005615"
        },
        "bcb1055fe41a8568a0b458744241af0d2ab61ab557303d6e806152acbf6bd1ac": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0032993"
        },
        "e8a1603e5a806d6f323e5c117782ba7270b84c88413a7a75ee00d1f44203a6d5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0070062"
        },
        "26b77fe653cccaa69d5cbdb2524ab02b632bef20c98995c934465437da89d2ce": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:1990188",
          "object": "NCBIGene:1499"
        },
        "c2cbf12144730714488bb0727dfc4140753e914d627710596a36ea96dc25844c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005041",
          "object": "NCBIGene:4040"
        },
        "a8667485dd1037f0cbcd5dc9f1c001df559e4c592fe127c22681b5fc9382e66c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0005886"
        },
        "d7290e222265cc5227e5d9c61e448eb3f4a55d42b16eb8c3cc1332d891813857": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0000978",
          "object": "NCBIGene:4609"
        },
        "e78c19214a3c018d58fa192db3e10e1ef0ed436fb0120c966b7cc4b32e7c22ca": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008144",
          "object": "GO:0060070"
        },
        "772bb8b024672670de35cecca2017d4e311ee6280a30e7c17b01c354c5560f6e": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005524",
          "object": "GO:0060070"
        },
        "cb812d97bdb10c7b03753984ecd6ce3d37a7b559cfcc93fd6974683dfdd2bf3a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005125",
          "object": "NCBIGene:7472"
        },
        "a409c168b9f542aeda99385fc424c906eb10c7a27bec3189785ae8a2c0ed03c7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:0031410"
        },
        "b4d137941c5896f05dd9fe5595b44d9f4d4910fdca7ab73aded36b58eb68fbee": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008201",
          "object": "NCBIGene:6422"
        },
        "7f8bcae276e67ff64050e179a65039c79a7d601dbe6b502f3d8b6ff22c92daad": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019901",
          "object": "UniProtKB:O14640"
        },
        "6684842031d9fc6465bac204424153d0d583133de6baca2fd7e30c3354cc6710": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070888",
          "object": "BFO:0000040"
        },
        "9ad6d013c8a4e27e2beef9e56b7e489895f7818b705363022360e2d31e327d9c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008144",
          "object": "GO:0070062"
        },
        "811f1f7bc31182381581f06d1b9cf256684b0061a695cc74782bb56bf6b1e6df": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008201",
          "object": "GO:0005622"
        },
        "f5365459dde93b05932d2444c432319b13c9d6c0dade995fc5a5eb4775b8fec9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003682",
          "object": "GO:0005654"
        },
        "75b52827be30f1980921ff18b354041cb77988d8a67b5ffb743a4987d8e721b5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0005813"
        },
        "763abd2df773e7c7f3c626886828b7f1ad951ff5add8951ccc7d099767804ed5": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0002039",
          "object": "UBERON:0001062"
        },
        "398aa9726d235d2ad30bb798486721040a43d9703b801b9e4a667b33ce3d9361": {
          "predicate": "biolink:part_of",
          "subject": "GO:1904928",
          "object": "ENVO:02500000"
        },
        "2cd327d55360e706c433c6ede7fa2733a0e873f65ed4a843f9eb0f73e73140e0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0005886"
        },
        "8560749baf4337671165eba1831259bb2c69cb13f9a34cdefe594d9387a7c6de": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0005737"
        },
        "a3d59ee343baa961d3a15b1dff61d5a2cc0fa06e93e4d46f2651965743bad9e0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019210",
          "object": "GO:1990851"
        },
        "dd35d32b9c3095b18deec9573e5959a9cf23a2f98af44fc39522c167dc796678": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005125",
          "object": "GO:0060070"
        },
        "b86bcfbd2793d95aa42532aa9de42bc76a0c912a13e791204f0f6c3e6f4cef49": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0032403",
          "object": "NCBIGene:4609"
        },
        "beab10fd71382ef8e7ae6ac044b3104828ca0d8a1f01a95758d6a1f4982798b0": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005041",
          "object": "GO:0060070"
        },
        "65e26868105637a7de06e4911e508a7c5f07081a0e340e0864f53fe6121feb90": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0016342"
        },
        "2785c679ce44e79c1ab0af8927428ef64a0a23e29fc0f6b8be7c47e65d687195": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003682",
          "object": "GO:0071339"
        },
        "079a19a96140235cbc0cef260eace085412ceba5954ce2def9e43abae8f39ee3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0005813"
        },
        "4eb266748c4a967017b03a1a4811146f91b408437647bd9f9394105c867fdc72": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019899",
          "object": "NCBIGene:5728"
        },
        "62631c7c950dc31d94863456047e2cd38097573588dc9e3c5b74df139dbf3889": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0016342"
        },
        "b31a983df709b961bdacc9ee0be92a17a5986f5f4773f3c6c5705fcb9767c121": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004197",
          "object": "NCBIGene:6422"
        },
        "32a576576ac470f5a6edf91fc4e1d66c44d3b1fe438e47b239a5882914c1c410": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051800",
          "object": "GO:0005654"
        },
        "9d2fdd90230edc5e60ee4d88d16de684e86dfe62aa4def02b6926264710ecd76": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042802",
          "object": "UBERON:0001062"
        },
        "bf542d06fdb7c634758bb8ca8a67dab7edbbea590ca25fe88b3cf034ce92ee54": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0035064",
          "object": "GO:0005654"
        },
        "1dc8b1c1d9738de4e21292f917e3128d4f49fcc0f1a3436f8bdd04566db3d08d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0035064",
          "object": "UBERON:0001062"
        },
        "a288e110d1f5341913e8ee4d8afa6a1e8276e8b95944168b0e9b1749d7e5d97b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003713",
          "object": "UBERON:0001062"
        },
        "9ae0a3fd4bcd392dbdf925f956fca43573623b1a20c22c0d083cbcc2490f5160": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0071944"
        },
        "ab62847c14c93c290b692ee4832d0107c860ba6630d74a5ae0367d9fb5e8903b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0005886"
        },
        "d0991ad4c5331b75a9f9c64bf5eccf3648cac696b270e7aa62ea1fb85d657096": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005622"
        },
        "b30ba1245ccc07d558b12802bb5526cd88fb96b9c8945e9e8d49b9a5834974e3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001228",
          "object": "GO:0032993"
        },
        "e931da6d32674ee6b168d73801dd60210261824a3c4ba0e7a1dc07c605713078": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042393",
          "object": "GO:0005634"
        },
        "6fe35dd7eb35520edd50a449033dfe9c0d487f738b2562c1ee176a3b7e9ed767": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0071944"
        },
        "c4fbcfb017f49e8177ff245ac4594d571ebbb8648269a971f2dd222767ddcdad": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:Q9BZK7"
        },
        "98c38ec5eebb7d1e1f59b4d1eb5487557d7fa709aca25166ca585b0743fb6702": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019900",
          "object": "ENVO:02500000"
        },
        "ff71c18544ca9e8aef7fbeec03a692ca23e3dedb610a8887729841db176e0753": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:1904928",
          "object": "NCBIGene:4040"
        },
        "d4467ecb088de061bd708a4248997930c8d8e1c2101fc34a9635e8e45842bbce": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1904928",
          "object": "GO:0005901"
        },
        "0384cbfdff14447b6a516eaf05dee4716649ae83108a6d5aada69988a042c49c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008022",
          "object": "UBERON:0001062"
        },
        "8158b5a73731a5671a7870335b3c7470b96b0decb365a807bbb346ab7fe7ad44": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008022",
          "object": "GO:0060070"
        },
        "f0118809a0118869726bf850b4efe4c822efdc63e0bfafefa161ba31dc53895c": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0000790"
        },
        "02cf3d7154d83e3eb02a1c7f6d078ef5ba36e2dcff8e53049571808aae38ab6b": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0071944"
        },
        "ee83d5b161de89eb891f865dcb969c340080352e3a56fde541f463e584d53cdd": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "BFO:0000040"
        },
        "838544d4693aba67fe44e52fe39c49a7f0dc685645955a2326f79409cf1702a0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005622"
        },
        "c7b5941ccdfe212c2db5bd7e7a90925deae53d20114099d7f2b245b485986b35": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030284",
          "object": "GO:0005667"
        },
        "179e6672679dd61a0fbf5215d22e4def6319559cdc6ca6c8ac91adcf00a2984e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003714",
          "object": "NCBIGene:6907"
        },
        "3bae65430410f6d9096b1a71103ecddacbf66b0389878707dd9a52d6c2605473": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0030877"
        },
        "600270c5a17ff2652ee684e889f3dd6124d0621a369384491391a2037cc35311": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070888",
          "object": "GO:0043234"
        },
        "fa363ef49398e9d98a5471718e30c63a020ccf2b4c90da1c423e50b553c11e88": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008201",
          "object": "GO:0005578"
        },
        "cc26d5d3b6971f57ebd0c9483e84f7144c88c289e41538a669d6f9cccaf39b7b": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:1990851"
        },
        "a7eb4371ca010a58a352cc87bab65059539967aa6844b6fffa9b0ac7ff267a68": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0051800",
          "object": "UBERON:0001062"
        },
        "faaf0d753d6c7a1b7c48051d95442e2b4db22629441aa7fac2de36b215d09125": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070888",
          "object": "GO:0005730"
        },
        "c4261d92bd0fd8c15db207010128d737f58d7fa6899e7055df65a50c566875fc": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030284",
          "object": "UBERON:0001062"
        },
        "41df9e1d89428ce221a60e1d31bdcdf34baa57332b517cb2a24529fba6938672": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0005913"
        },
        "0d74e765800c2172af55117930cbfe1b89826526aeb1ceecc5f1d5c6f5618ce0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008201",
          "object": "GO:0005615"
        },
        "8fd324d193e017c36a4e22342e9a3bb4df2ba67f55f2781ea9d9cedd09b8c704": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030331",
          "object": "UniProtKB:P35222"
        },
        "a9cc08ddbba2ce4774f376a7443b6a9b5a57ece6e3d9b9aa5b0825cdeaba2bc2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051059",
          "object": "GO:0005634"
        },
        "e1a06789df3035123d94a239d8739d2a653fccd213c6ab97d556dcdfcb8ef30b": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:6422"
        },
        "7a32a0b84f592f96cbb8e62adc2be84c3d7be385b09a703cabc5287802245297": {
          "predicate": "biolink:part_of",
          "subject": "GO:0046982",
          "object": "ENVO:02500000"
        },
        "0f8ef2758949d3f20a38d736a8dd34e1274f94fea1420d20a306eb5fd95452f8": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042803",
          "object": "UniProtKB:Q00604"
        },
        "3edfcab94998f6cdbf3764c10bfe64c9ecf0aee65015767358a6d740beceabc8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004438",
          "object": "GO:0005737"
        },
        "7dc1b591638f1f8db720063340fe994256558c9afc674567d1238dcb4ae5b00b": {
          "predicate": "biolink:part_of",
          "subject": "GO:0035064",
          "object": "ENVO:02500000"
        },
        "8bf049789d39743e3496366f05aee422b884e73bb5896fd346fc2aaf9272d34a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0031625",
          "object": "UniProtKB:Q9H461"
        },
        "9cfd8bdf4bd94cda4ec0cb70686be7567d3260745799268c7316769632c8eb45": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0002039",
          "object": "NCBIGene:2932"
        },
        "f7626d4ebe9085155bd0b12435dbca473da26b13283f81fd2e4ae2a87f47e18c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042802",
          "object": "UniProtKB:O14640"
        },
        "f83322adf4d6e7d884bf873a5fb8b6d27eadd08085895f649f646e267fca0372": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0050321",
          "object": "GO:0030877"
        },
        "f8529477a60af747f3be5d0fe0f7a6d7ac1a4c47d8fd8a1f3efaca950487fdc0": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0051717",
          "object": "UBERON:0001062"
        },
        "d34fc4f113d8f7160c17c807b09c3f37d99849953e0778c17709635b3996167e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0031625",
          "object": "NCBIGene:8325"
        },
        "c568b346188cdf1669e6b327fc4967df7c2dd3f47e054d9d49442291952cff19": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "NCBIGene:5728"
        },
        "2b68e0dbc75589cb1e5e4510c0960dd5bc9e0671661fd54abfa3e17451cda1ab": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "BFO:0000040"
        },
        "ee7a6718ae10870fb182d13708e419a804ebfc2fd6e7ddd86cbe3a3e6f1a3152": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0005938"
        },
        "28c81c72cf5fd52054be1275f4c496e1f3dcd0301bb51e39c3b8dd910048df02": {
          "predicate": "biolink:part_of",
          "subject": "GO:0045296",
          "object": "GO:0060070"
        },
        "cedc8512bad1bf6770dcc61f0ef74a480250b90ef0393d73f669040cfbfc566d": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070742",
          "object": "GO:0060070"
        },
        "ddc5bfb143670b70db6a3aa5432938a09020cf302024140aae4bbac35047458a": {
          "predicate": "biolink:part_of",
          "subject": "GO:0043565",
          "object": "GO:0060070"
        },
        "fc5584bebfec99336fcea03d964b136098fbf9cc15f41be9f18b9a8e968ddbc5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019210",
          "object": "GO:0031410"
        },
        "8d1d9c0246d9e5a4232ed568beaefa63a679d3e2f18630d3653a8bab74783534": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003678",
          "object": "GO:0005654"
        },
        "20008ff7dcac772483f9e41c95dbb8bf3e1117c300bd69678c7b78864d1a9413": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0030877"
        },
        "543cf1b65237a586dd9dc20bcf026a3b5d12762adb4ea843b90e36dbf3765cfb": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:0070062"
        },
        "810b6c98c092e9f04a802c316e4baa6e79141ba318beddf1991ad2aa65b949f5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004722",
          "object": "GO:0016324"
        },
        "6346bb9264445ff2357b695b282e47789031520d911b39ea3882ba956ffede55": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0045294",
          "object": "NCBIGene:1499"
        },
        "9f11d5cbb95cdca023dc5106edc7a282917354dc018e98d770e741bcac9caa29": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004438",
          "object": "UniProtKB:P60484"
        },
        "ad990f3b0e8bbfa45bbf7c887a58556a0a86f802a836df8d005ce48aa74bcf8f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0070369"
        },
        "d3554fcae944da60400c6935c80940b32a2d33d3d3a841d2f894f9e0db0215b7": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:P09544"
        },
        "ca44595f165a546feb7cd3bb81d9bac3fc606c0fbcf6859e7af7dcdb9ed0e532": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004674",
          "object": "GO:0005813"
        },
        "dac6b61d3a350beef27d8814a9eda5d10540d816e92c3ad6cc2afb81c0e34486": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0005719"
        },
        "7f07e25d9a441d7d2063fed46a75eaa7e486fcc9b61322a41b638ef2b70c48d8": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001085",
          "object": "GO:0060070"
        },
        "11289d28045a76cf0b468a501d1d72659f6e66c6d6e73f82fca93d2d92256f16": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0070062"
        },
        "826cbf484af388de3d90a014976208ef3a62e6322f220dae9fe0789def2266b3": {
          "predicate": "biolink:part_of",
          "subject": "GO:0042813",
          "object": "GO:0060070"
        },
        "bd2dc56eae0fd501db96d2cb49668ce30c82a2fe5c8c380b5f92801febe6944a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004674",
          "object": "GO:0005634"
        },
        "a3b035e19ca43bd2cca5bf697dbf32bf5c36cf62ab5ad8e9d5c238c2f4ecbec5": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008013",
          "object": "GO:0060070"
        },
        "fc70dd8d882ad221fcbce2bcc7b5ff7a2608f03445295fbbe80f6d67b6c285c3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001077",
          "object": "GO:0005634"
        },
        "2ccc4b74c6a2ba136a6c91975c433b0a057f699fdeea945417178cd927c1657a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0035326",
          "object": "NCBIGene:51176"
        },
        "7c062378f1f7d75f292f953873d294702b71baa78ee66412a8c5e1a3868aae18": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0016328"
        },
        "594d7e104741ab424974f19997676b63933e02bf3a7d3b53573cb79cc329b7fd": {
          "predicate": "biolink:part_of",
          "subject": "GO:0051800",
          "object": "GO:0060070"
        },
        "3e3fcc7f65e7ee5162d742e41cbd6089c47aba5c1ac7486fc2cb4ce2cb986d93": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0005737"
        },
        "7da2096da1b0aa4fe393a5b9df11b4c9882e66ab08a00e65c531fa2b5a0444cf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0005737"
        },
        "be29011ee24bce2a1ed5d2ffc0fb414ff3cb95ff2f2ad523a009ff38d7cc6c39": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070412",
          "object": "UBERON:0001062"
        },
        "7769f4ab0e8ca7461ab2d236fe41ebeeb16face00122253f6bbf4c1125259265": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005615"
        },
        "5f4b148f3fe9e8cdbd2b4eebcdd279add078743ae9ca102fece10bdc2a043baf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0047485",
          "object": "GO:0017053"
        },
        "e8b0aad54e80caa147e7ac059d53a8cadfa1f07a19558d75c2805119cedb7a4e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0005938"
        },
        "58f6fcde054e545d7a8c0f1a898dfbe546bd9091e727f20013cde1c789ff9af6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0070369"
        },
        "de9c6b15f27792a559766af4f4345a96762a40f8dec877995829f06ff3d0d91a": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:7471"
        },
        "e1900c95edf9f439e7a68eb0b43a174726e24833c9ddf51faf8a94b921f87948": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0005634"
        },
        "8635380cf6411c42dea6bc21b2f3256ff9f49816c70d0958e5d7d123cdcfcf88": {
          "predicate": "biolink:part_of",
          "subject": "GO:0032403",
          "object": "ENVO:02500000"
        },
        "a73af294f554dde5f4b0906062adcb114d472b21a8145860a3ab2efa144cd400": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005719"
        },
        "9e8f2d27c0bc29c405d36ed5e5c8e3f68e71bc3914ccd486e8c2cdc1ea83ff6a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0005813"
        },
        "e7ff2e8e7673514ac9205f1cbe4c9ac0a0ca2ea74c0631cfb22ead6d19fa8ffa": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008022",
          "object": "UniProtKB:O60907"
        },
        "32cc50bf2f407156e33ce716e7201a30acb7aa0e970bbfbb17ecf3bc87c953dc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0071339"
        },
        "c175d08e93a6b00898f34dda6ae526c904e9acc170f03dc6a1d565dce3b4aed1": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005634"
        },
        "5b942480de57382e60d1832e33b4956f090a7e9e03e440732b3608f1e616672f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005769"
        },
        "74b4649bc6a56a3473ac9c2bea21f105c84821b78b4bf4bb00ce9db687b40988": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019955",
          "object": "GO:0009986"
        },
        "4e04bc2cb343c4a3f72e75a449c8f73f1ef8b4207482166b2c7424413681f68c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004674",
          "object": "GO:0005654"
        },
        "0de9f2e4f4c4616b18991a67ed93fc66e5921ccccd921baa4d8f1f008d616a68": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042393",
          "object": "NCBIGene:79718"
        },
        "e7022b0730c9cd3d074b67dbc826525303efa52e11478617788fa465a1a4bf1b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0070062"
        },
        "72746c878a21fbb8d8b089c7e4f82be6662930987941b1bed79fe611774d0165": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019210",
          "object": "UniProtKB:O75581"
        },
        "7c6e17691059545d6b4721875a710d85cbab5f852271724473eeeedb3c2dca45": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070742",
          "object": "UniProtKB:Q9UJU2"
        },
        "9903750ee2c05fe9bd4378d0b7856ae0fd9462ebd6699fd67b6eafd0739d958f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005913"
        },
        "3d38ccd70f2bb096589339a35e5f809151ee83781814162328f7143da0fe9aaf": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:7473"
        },
        "61e8ee952363046fd2fcc3c11c35543ad8a56d83331b982812412747a2a49b86": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:O43623"
        },
        "b0dd327d5cd1f899868e3f54fa306d2fc94140598aca42468d594744708667ec": {
          "predicate": "biolink:part_of",
          "subject": "GO:0050321",
          "object": "ENVO:02500000"
        },
        "2571cdfc21c383dfd10dbd29e5627871d95e2c2618b7976bafb8b1534687067f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051059",
          "object": "GO:0030877"
        },
        "46d51e551ce9fd46b33cb464a7af1f5c7f494792a7e3ab7ab472dcae37b99505": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008022",
          "object": "ENVO:02500000"
        },
        "bb5785881e17f0acb98006609c3a714dd320eaebfb0910874fc8e3522f8eb39a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001228",
          "object": "GO:0005667"
        },
        "0cb7b3b79fae66e835af503fb1b8a8ae66584092f45660d45939d37216269545": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0010997",
          "object": "GO:0005737"
        },
        "1667ca8f323e1afc52048b54ea01efb871ca1432ad11048a5b27c6df63ab2ca6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001085",
          "object": "GO:0030877"
        },
        "48c07c751c68265e9e9bf12712e8d5baac6b430ce36852c6f21584c101948435": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "UniProtKB:Q9BZK7"
        },
        "d2bff0f23fd7dbeeb5ac0324a52931c2df2e61c247e9e0857f0853e7c5c0243b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004438",
          "object": "GO:0005654"
        },
        "59e4e96fe7f45f7c8da8eb6b63a8e3f711c0012423635872dcae0bdf79f68d47": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0005913"
        },
        "84d2008fff41c5855c88baf4f6f7d74eca0d67a63d88eee2b1808935f3137067": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:P04628"
        },
        "44ab1c819e242b509b5223e625b4f982912ae4e27280b4321e08616a79b1476c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001085",
          "object": "GO:0005737"
        },
        "88094ae339427a75c6a5b57dd1d6255bcfde98562a8a572c6a81ddaf0f86a0e3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0030877"
        },
        "97c4eb669036a0db5a711fc36ccf9be6a6b320ff2b6ee927a75f337085a544d0": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "UniProtKB:Q9UP38"
        },
        "5b789550be365e23b748881b62ff20c679dd344f055c46885c2292e7b7ae42dd": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051800",
          "object": "GO:0042995"
        },
        "cc14f9a6ac3f8065de806b027bd5479d4463ddf9a34a2839fdb1115072b02c27": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0002039",
          "object": "UniProtKB:P49841"
        },
        "92a7a2d4de3d7e76f2ecd9589e43b65de76bf069ffdaec8463643e44e62474fd": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0051800",
          "object": "NCBIGene:5728"
        },
        "8a685ff1a0c5e90eefb48f916838e51140dee25f2d8712ebcff6cb6e329d3824": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "BFO:0000040"
        },
        "c94190bab93ef38ddb08720f4f97e47d2063d4c2b81c950abe1307a7a90df8bc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0009898"
        },
        "dac311a15ea015fa2b5eba01852bd679c4900048f9e3fe96d8426faad1666ca0": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001228",
          "object": "UBERON:0001062"
        },
        "b50cb7aa3e11050f3df972f10608459bc8168810a5e61536d4c3d7273ba25518": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0017053"
        },
        "2d5a950e322c2ac95af111725d979e20b2a56884c5daf8e5dc46490fc205c6ac": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0070062"
        },
        "a2d00f096c391fe49f190872912eb3af15a227bd14b40ef276e57fb73f7a6b7b": {
          "predicate": "biolink:part_of",
          "subject": "GO:0051059",
          "object": "ENVO:02500000"
        },
        "596f9294ccc4eb1fc24fe4991d9128f304d5e0aabc6fe99f88af6ce36bdc87e2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004725",
          "object": "GO:0009898"
        },
        "b03a1ae30a90845be5163d543598673b558e5dc20455284becb9eac571501489": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0005737"
        },
        "dbe8241935b9b2a15a21ef6f825bc6c1ff16eadbeb19747331b6703fd93a13aa": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0032993"
        },
        "7ae7a86ef1a6925e842754c116b572067abe4e8329b713562ca00f09f1ccc25b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "NCBIGene:7976"
        },
        "a51ad83a174f5b292bcb433b8d5909a2e03008fe16c0cbacefc92227c97ec311": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1904928",
          "object": "GO:0005794"
        },
        "7934d050ab8c99028fc4fdf2404ab29e88643a83388d1c4cc56f7306d7b62352": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070491",
          "object": "GO:0043234"
        },
        "be19371bd3cc1d9b27408024bd1359c41921a0cb1103ea56a682d5cac7efa467": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001077",
          "object": "NCBIGene:4609"
        },
        "8cee1e7a0db217dad1bed59fb339f3db5dccd1c1b01a10b528acae3e9da15642": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0034236",
          "object": "GO:0005813"
        },
        "5fd9bd37858d838a8c122842ea9e0e5a40556bc164944cb9eb16ffa8fe0d2f86": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0005886"
        },
        "875d1bb98b5d6f53acf1a70cceafa340dc9c8682fe20fd40b7b54d67b48e42cd": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0005578"
        },
        "1a902404100141e14b6df99a84b45b601d30e6015dd14c4ece43f31deddc909b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070742",
          "object": "UBERON:0001062"
        },
        "49ee11162fb8f50c070b64b179e5daa2a36a408ad0d057dec4809b2390033196": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0000977",
          "object": "NCBIGene:51176"
        },
        "9284754b8148bb9338bd577144ba8c9d36dac66e7bfafdc29a69e01b65820451": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0048018",
          "object": "NCBIGene:89780"
        },
        "7d127fdfc8e938f08f794847615a30409e0496915a241beff3c8584ea8917fb9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008134",
          "object": "GO:0017053"
        },
        "43c5342c4929adaa13b4bb30adcde3cf5dc279e0c4752f6fbdb515e2cfc490b9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005886"
        },
        "74ba81ca3ee667910893b7c748c04f6d66f873ad89e2429ecbc956b208b0768e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051717",
          "object": "GO:0016324"
        },
        "5a732dbd719c5996dbf05e21897c5d4834e196333d6ea9aa53081dd78e8fbcb7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0016323"
        },
        "0d2533e1f4faaa2e775e661b30efee48be19e5d8883a8724429100021f27b003": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005737"
        },
        "94a9371d42f9bed68054e7b2f9a6c6dc077de2d1e79315affc81bee361305d44": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0005813"
        },
        "2727764efab8e7cc457c27f11a4045436ae66aac55990268127a0082d55fc8c3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030331",
          "object": "NCBIGene:51176"
        },
        "01f1630703d94d7d854413f91d45c3fbd285aa9262be73146aad5f85136911f5": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070491",
          "object": "ENVO:02500000"
        },
        "654fb1edaadd0b4e20be1f1847b46b5c6d32bdb4903cbc8a2833de90e916d18b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044212",
          "object": "NCBIGene:6907"
        },
        "80e10cf6a8c25f11b4e01eefb335897ffc82d70c20f2455b5984e6bc2924ef3c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004674",
          "object": "GO:0005886"
        },
        "51afc4fde031a7c687f7e2abecd46a3b4ad4e0084f6c03b7b70a119173314ee8": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005730"
        },
        "81d8bb6b4acb50c5b0e01395ec16f4ebeace315f6ae2405c5d09274bbe7a746a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0070062"
        },
        "e914f89ae61b59ddf310a88d81b9154435809d08df5d9c84c3d43e44dc44ea24": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004438",
          "object": "GO:0005886"
        },
        "8d47d0467305e34335b64858fae5f1af965fe3db75e41f53f5606da480cf9d93": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0017053"
        },
        "7bd156930b3b0b78e9e733850bb43430b867e0156b43fbf2b95e377ea5aff306": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:6907"
        },
        "88d0f760e5ab6016f860bf16f2def82e71bf78f692131a04b144d8b4481989f7": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005125",
          "object": "UniProtKB:P09544"
        },
        "777e85b481d26724545f80a4bcd6c4918bcb0aa9e8710f78d376fa2c0fbc46b2": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019904",
          "object": "GO:0060070"
        },
        "7f7303e67271872d0bb0b7484f9be5f5e51f5d1124404ef441b7eb2a567330c6": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0045296",
          "object": "NCBIGene:1499"
        },
        "9b421d711b8d99a04f454e50273a66b3622da4f78e048eafa0e06cc3bfe1be5d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0016323"
        },
        "6a36fd0a9187f1de0e0aa3e29fa67211302f57a3dfaee63c7335ad6c728fd0c4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0043565",
          "object": "GO:0000790"
        },
        "64ea0dbabe9b6b39f94557df788ddf6fdcd26464da038d95dcee8f3d3c6f1929": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:Q9UJU2"
        },
        "19870a93e995c174f4cd27540a13e0ec891dc802ac07c0aef5c42f05d8f5d2d8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005829"
        },
        "c1fbad3bdf30612beb0bbaf11b072b6d75e5e4a0fd290ef29bed37319338376a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0047485",
          "object": "GO:0000118"
        },
        "23991645bfb601eef50b2d521745f5adbec6223ef9b765c77607a8bf5d2cf3ec": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0030877"
        },
        "c4bb1d9340cd78ee2c87ede39bf9b457755d44f01cdf47f8c53bc15d3dd7292a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0016328"
        },
        "f270a5327a3b0a5723ccaa68837d4ef6aebd87a8c74f382c2b3f93e6a76d727f": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003714",
          "object": "UBERON:0001062"
        },
        "561f13bb657f09564acd56049bb7c9ba2f84e8d5a69480937778146f73594241": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0046982",
          "object": "GO:0005886"
        },
        "85958d8bbad0fa21debd1b966498dde8efdbc6c404b34512a7ccc12cb81e970a": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070888",
          "object": "GO:0060070"
        },
        "c34b2ccef99ac40620189e8d66997322101d94ff6def1b235000d64523a93391": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019210",
          "object": "GO:0009986"
        },
        "5bbb45b468113f6b5aa79e27e8b324c1e17f7e82f12debaf0d6f45697577290f": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005615"
        },
        "4c4f2f54b687e462aa6f6f677d717a4c71bbcaba4edc73bc8e15306352bb9269": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008201",
          "object": "GO:0060070"
        },
        "6a2f62dc1b3ce216037a696a32cb7e85dc597a647c048e31dd281cc6dbc52cfa": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003714",
          "object": "NCBIGene:79718"
        },
        "83d75ca0c913ff76b5d2133804b8fc1229a5901f63cce0ad6478051be6cc4e82": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0070369"
        },
        "a28a49d7db31df5ad1fdec0f2d64671c07085365da0f3aa90928540568f47384": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003678",
          "object": "ENVO:02500000"
        },
        "e158d2666c0ea184b302c0fbc61fe12bee226bfd2aa10dc57519a39d0b3a2131": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019534",
          "object": "NCBIGene:4040"
        },
        "38e11cb000c2ba98fff7f0149e77adaf2a02ed2e5a1cb6932266202b01f06627": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019904",
          "object": "ENVO:02500000"
        },
        "3c63d28ff308501301560ac7bcef434f3c0f5b5c80fe56f26bc0a6517be4e44c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:1904928",
          "object": "UBERON:0001062"
        },
        "a6205b999197b0037a82e5124340d5c53d324ab2a0e41fc635923cf3f2aa2431": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0070062"
        },
        "d7cc9e20d44a4e601e563fdfbe531caa14a0e337c1fe91e46ff159eeed639e02": {
          "predicate": "biolink:part_of",
          "subject": "GO:0043565",
          "object": "ENVO:02500000"
        },
        "16c16e72f58a123b05cebaa55bf6ab5a6965988dba789f5c5ace3effae449419": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008134",
          "object": "ENVO:02500000"
        },
        "55108095eb8ef60414dd4d101f9f94a257e854b5548f97bdf0ae71ab059ba94e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005125",
          "object": "UBERON:0001062"
        },
        "045c1e49387cec21a17a7f80497ded8c6a8c482bca7ff09aae7059b062a14827": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0005634"
        },
        "f47aae6bdcbb2d26db4b35b9cfa3643090fd8c978681bc292fa1faa95e271acc": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0009986"
        },
        "be50416ba1f3517c1367e31e80a5c76cd34aa42861dc4192b3131fe25136e84d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005125",
          "object": "GO:0031012"
        },
        "15c7bcf9b4b4ef84510d850a591eb9cc772b30c87385c0f712f01d985362cd00": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042393",
          "object": "GO:0000118"
        },
        "5558845935eb20b993391f9e6782c5ef21c44b6bbf02e7f81f1b92126b70de9d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070888",
          "object": "GO:0005634"
        },
        "9570a546699f8ea707c22b4399747639e25e332252159169341db57e08b2aec3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005524",
          "object": "GO:0005654"
        },
        "914c7eceaa9fbd17542f61444b12068d7e75cf4ec5efb6168563f96a3424b6e6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042393",
          "object": "GO:0017053"
        },
        "143aff811d2a412052365932ce4b906bced7a42e4c361c7186699b673d46906c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001228",
          "object": "GO:0005634"
        },
        "87a427a1ce5cb246f6fe05553ed7b1e0421a97bf8b7052ed111d0fc565fb332f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0005913"
        },
        "ca87a6dc60a4ffdec1a28d73da3f136139f613aae5493fada6755143b5830437": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001077",
          "object": "GO:0043234"
        },
        "b60922be072f8cf815b0bb91ab8c82e4577c3928614468621b0f2e6b86473741": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070016",
          "object": "GO:0005737"
        },
        "f9bbc29641191272d288b8f9b04bf35a87c04d7f77d51ec2e82d4a899c1ec6b4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "BFO:0000040"
        },
        "006375b0ea79d580fc9d689426b2724c179213525b1bfc3cd6f066a51238393e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0070062"
        },
        "9921dd47e3880d5cd81437709723541f3d827ff2bdcce0563e5be0bb5fed2361": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0005829"
        },
        "510f7d8edb9bfbba0f5c4f53a40718e6a6965379eebb370704b6b8ee9f07d16e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0032993"
        },
        "1a773f7240d10f137c15c291c0582193331621287297d1aa6b35faa017e0c9ab": {
          "predicate": "biolink:part_of",
          "subject": "ENVO:02500000",
          "object": "GO:0060070"
        },
        "bf096e96e8bd734269ba93f8db56c33e5a43888f9a7ff911778827a1d4f884e8": {
          "predicate": "biolink:part_of",
          "subject": "GO:0046982",
          "object": "GO:0060070"
        },
        "fcfd6ede52404d9980f155fcc7520f22c591701e9082e18f25b46cc18182dd8e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0000978",
          "object": "UniProtKB:P01106"
        },
        "76e1492851ee1983389054397c010ab0c7f85b3a193fa0dbb4605c6d291a7940": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0000977",
          "object": "GO:0005737"
        },
        "7300c8f161a754eba3d6dd6441df6725b286915a6dbdd28a0d95eeae4f23d54e": {
          "predicate": "biolink:part_of",
          "subject": "GO:0042393",
          "object": "ENVO:02500000"
        },
        "b8e92556172053c8830dc22073eff7ea0fdb802cc7eefdad88e788d5bd97df00": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051800",
          "object": "GO:0005886"
        },
        "62fbce1bbbd6d790938f8db596f8a035f9ba28c3164e0faa666c08272a1ea33e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0050321",
          "object": "UniProtKB:P49841"
        },
        "47aa944379fcb30d8aec73dcd81dbda2878c2448246df4e0120916506eaaca0d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0005737"
        },
        "5c5de0ae2ccd3730929fe2b7e89808743109627c10f9990f216db54dfc52bbb5": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0000977",
          "object": "UniProtKB:Q9UJU2"
        },
        "da921d4887c04c7590832b7d43d30f0d37c2c87552be67f49d527c914f847e90": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003714",
          "object": "GO:0000118"
        },
        "7d3c0c7104751c671ab0cd41b085722d42bb34056e66af68ebc58db397a94b45": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005813"
        },
        "5357fdb6cf3f08b651c893a66d47e9fa07ad043340eb4644070c9767ef38c9f2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0005925"
        },
        "2c5d6905a714f0835969e7c92f41004c8286d77a632a149d51a4f1f57f72b43b": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019210",
          "object": "ENVO:02500000"
        },
        "200ce4e4e8dd56f00c89b30b04b07d905dbddb62f961cb28884f94cca6751421": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0005654"
        },
        "ce6021e6388f92368f8ef786e11f873486e915a5322aa93b4a36055ebf97becc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0031410"
        },
        "e922fa322b38829923ef2d3bd78db73450cb6daf341bc232cfb148b38e2ef774": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0000978",
          "object": "GO:0005634"
        },
        "912627b97647d3d142b49dc4e371b828f427090744a5beafb58bcf3c024d563b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030284",
          "object": "GO:0032993"
        },
        "ab31e28af21eff2236415f9c3518f057583a443b6ed78695acb5200ee94a2c94": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008201",
          "object": "ENVO:02500000"
        },
        "53d3766b441dcfd46b6c1dc7ec19db629d86ad66ec8b1bb54415378c20b063fc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003714",
          "object": "GO:0005634"
        },
        "4ce1f6c019b55dc1de0ecbc2008e01366b6c3adbd994e088451c7e1aa9397ba0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005938"
        },
        "4faeba036fe7046212816c0fc334025fe5a8f8b7f255e77bff50e8ae0e943f4e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0032993"
        },
        "f28063fe958f816f999324ddcdc616b76468f3de06d5741411bc5d1e61ea7680": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019955",
          "object": "GO:0005886"
        },
        "f7bf999d09e08c5a561a6a07d076edbba3aa6ff51b8e9d23ed208ec0992725a4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0009986"
        },
        "40bf96acf233d19986f1e8721a47b97e4b5bb7beedcef338b926791bd585f86d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019904",
          "object": "GO:0005634"
        },
        "475bfa0a4740ef930d7bca7445a36cf3d7a0bc9251abfcd32ebb0493af614ace": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005737"
        },
        "4b462c34ff37b0f3d84760a04b100c54eabce77c32b7011ae73499d3ac59327d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "BFO:0000040"
        },
        "1ae6a99b9a475b218201b356c078c928230903919064188562f1331623638a40": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0046982",
          "object": "UniProtKB:Q92997"
        },
        "bef61f6bf23dbe39fe7988963888ff4fa2469da3f5976b7a6e21714f83e107f9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0005829"
        },
        "47fcf7b927aff343d10e447acbb9e825e3983d04239c739abf8bdddc957a51db": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0010997",
          "object": "UBERON:0001062"
        },
        "cacf2f3d44b3cf31b4d04923910653c4e762e906d326e8825fdb3802f6a17b10": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019210",
          "object": "GO:0005769"
        },
        "1a8419234b412541e3b9b84b091281e7d345faedc9525007366faa43048f94d4": {
          "predicate": "biolink:part_of",
          "subject": "GO:0044212",
          "object": "ENVO:02500000"
        },
        "0bf96e3670b9245cfb8991b67c92d438f3bef0fc39f93b10cd62cd67fab0d278": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0000118"
        },
        "29318194fbfd39c1d756c98942fc1d14f15e979f444f55cd5b9ab7a6aa3d0049": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001102",
          "object": "UBERON:0001062"
        },
        "554e1ddac2589fedd8d8f0363e510379b058160bf5095ae87bdedb3cfcc619d6": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070412",
          "object": "GO:0060070"
        },
        "31253dd01ca157a1281669c906cff346706999b3930c776c4a2cf3c0b9902d98": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "NCBIGene:57680"
        },
        "0a21d4090ee468084a03a4c800d072d5eb22de2d089af342e32c6b877aee9b33": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0032403",
          "object": "GO:0005634"
        },
        "f404115f53a2c0356948eee12f7e3e5743f02f2072a7354202a7c15fd4198e4a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0016323"
        },
        "7b81b51871d79c33c3be438ce41c2d2d0d2fb53608e837d27bc412a8f70c9ae8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0016323"
        },
        "953e3650fcc12e0e95babebf1564ba52bf387290e1491e7f7aab83e5b9b30973": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008144",
          "object": "UniProtKB:Q8N474"
        },
        "a6c94ebcc08cd73035b30da7e0766bcaad5cda59562b11cf3ecd67cf738998f9": {
          "predicate": "biolink:part_of",
          "subject": "GO:0044212",
          "object": "GO:0060070"
        },
        "8b08dd20806e4b7f8ffdfd52582f5fc7fd714920efcc682bbfb71a3cae810d3c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019904",
          "object": "UBERON:0001062"
        },
        "58003a6391b3c8e14840569c510127ade16f8869059da3c7801d3b01bbb5f914": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:0005794"
        },
        "55e9acea720fbb16b6e4d7329c787467bd49abbe34670f002116cf4af79fd81d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019534",
          "object": "GO:1990851"
        },
        "55531a68bc1477223dd9f2b4a3dc58ca8204b4517f91eb9becb40b2db6f7d73e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005524",
          "object": "UBERON:0001062"
        },
        "45ce3349d21c465a64d31af9de0b8eccbc2accbb500b55efdc6e8b1b940fadbf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008094",
          "object": "GO:0005654"
        },
        "b9b03a70ceda3b8d11c1f113ee80eaf055e573a25f47ac3339dc72f42990630c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070888",
          "object": "GO:0005654"
        },
        "2dfc690bada90210ded168d54de525685ee264f5e9ba7903354aee2bdfb5fa49": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0071944"
        },
        "b85358be5ac7c9290cf657f60d3c560e52cb86626281856c8748b32ee364128e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008201",
          "object": "BFO:0000040"
        },
        "c35f070d8bc899035ea2f78695540106c5012bec30ce0b2eb33a7b3c8e000652": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019534",
          "object": "GO:0031410"
        },
        "4ffcc47110e9345932fadd9dc707b04c2cbbc2dd8284f6c2aca78b88acf0f76c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019899",
          "object": "GO:0016324"
        },
        "8d475429608453e05fecf4074b7bfe3ba9f35108451165d9dc59f3f1e81391cd": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:O75581"
        },
        "09a4846464ee0f64101ac3d0f55afd1dfd4e0ba7f1fd0cf31d0289f0002ae275": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:1990851"
        },
        "baa2baf766a2b93c25c05a774c969e0ab024eb938cf19bda8752612e81cf5611": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0042995"
        },
        "9d5fc60cdf320f1a25fd612c39dc32165e77f3f8aeccaf3798789794ea03a262": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "UniProtKB:Q9ULV1"
        },
        "bdb798d5bc6fcfe7f66b134f8793a8b2fca55c2676715ee15ac6cae2022a71ea": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "NCBIGene:8322"
        },
        "29f4de1e33d8cf8d8aa8e281178535028dacb5c66684b3b4ccf72c818dd888c6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0050321",
          "object": "GO:0005737"
        },
        "8814c5cde8413ba3b459d43cbf5c5702cfc3f80b05a805fadb519a35f6638682": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005829"
        },
        "06860b31344fb94cbae71d6eec5a6fdec95c32fbc0824cc21f837a36ca69c404": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0032993"
        },
        "a80af2c7616b2db810f2191f6c486a18eb7bd580fd6ece8aa10bb9dcbaa01090": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0005829"
        },
        "5e2d5f3a39d9d555fa93a349e0b5cc2792c7641d59120765ffb68efe3bcad4e4": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0010997",
          "object": "NCBIGene:5728"
        },
        "78abd9614d63350a51c75b3e23fa01028bf09ca401498f4909c6c03253005539": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0005913"
        },
        "74388cf3fe36904fcf8e9f3774c3e3240b0c9507b845f3b4123a80daf78d901d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0051717",
          "object": "NCBIGene:5728"
        },
        "52a61dc5f3c2d60276e353c9f5a022f75bda85740045699e2e5b14c1f98e25f4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0016342"
        },
        "48ad7a4f787e672cd5a591c3974254e91d7c377d56d590dc35963e0ae9daf136": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0005719"
        },
        "7c09cfab7d1fb96691dc6c6710d7115f69d36dba075adf06b9a992c00e4f7ea4": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0016324"
        },
        "2ebdf7449a553de7ad0938190df7128efc8c37f29e290ec725c75341f689dec6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0048471"
        },
        "34dde84c1c61f74997fcb79879d6f3055292a84e4fb8a1c46040df72c1fe2f42": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0071944"
        },
        "14cc8e383b5d00a528d04fe0ce7faa854f1a58e21e18c5ca1b867aa63c631f7b": {
          "predicate": "biolink:part_of",
          "subject": "GO:0002039",
          "object": "ENVO:02500000"
        },
        "6ffbbaa5943639799a4d0fc3bd7e7270dc9ec74340b0e9c8dc8a2f32aa48f2a4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:0005769"
        },
        "e6772824bd51d256c54403ec3346e48f00ecdd093dab2e4fd345ca6376548919": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0016323"
        },
        "79c1750ded3a4afb26b9fa8fd6c2d2da25416d615709a7f2bcac1c10c9cc921f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0005813"
        },
        "caba089266b562d938d17eeb87f5256e3cabb9a266f6c91c164b45807efe6961": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0016342"
        },
        "e68f64278d2c96f5051bf1d134968d84623ab76a82be150b152e505913e45989": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0005634"
        },
        "c280e2e4bb908fac3c9966edeb8d9b78e4bba003670f317f3717a126690cbed0": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001102",
          "object": "ENVO:02500000"
        },
        "cd567dd30e3c75ea5d3f724fb77e4cc84897d610e3e933122cdad457be5e0559": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0016314",
          "object": "UBERON:0001062"
        },
        "cb096a68c50046c328e379fac1c95c20fd0edfc3e0d2612bcc730d55887ebe64": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0031625",
          "object": "GO:0005886"
        },
        "277267b614f8be8988ac95aa1ed4adf760c6fe234487c38242379e2c4fd11405": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:P56703"
        },
        "eb3ad0e136d393ba38623005c9075a0cf08cbcfe31fbb598452a290356f12ace": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008134",
          "object": "UBERON:0001062"
        },
        "33bf07bec50cf84fd48a2d7c35aafc2526b4553645707a4a1bd61f1b37c5c235": {
          "predicate": "biolink:part_of",
          "subject": "GO:0030284",
          "object": "GO:0060070"
        },
        "2d5fcf0ab69b6d8993607de816d7da444160cf2a28035793aa2edc16a9af7e4d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0048471"
        },
        "9322192f7f1cb5285a158c4f4b11716a6685d1305cbbb0f205dc6cda71dd4b20": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0070369"
        },
        "386ed2fbf355740047d08583bc186c22a0efc171c221fdbfa75f258061d235e5": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:P60484"
        },
        "0973a9a1326a76ced70ff0d931713f18a3f0efeb56c68c09ceb175aa47b63353": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0005829"
        },
        "75f7487773a3bbcbf48cd32bc593f0de23244e54ec35443f4d9b0ccef8b59efc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0016328"
        },
        "def460b311a35c613e61cc5c0f28e324617c0f34b07360d13e69e133c102a229": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005769"
        },
        "d89ea9df8cc4a84b7a72533767bae66538ba0813b8fa227ca09451f69d44260a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044212",
          "object": "NCBIGene:7471"
        },
        "896fc478cb17c33b65ad74f1f4a3bd74b99d630aa828c444dd813f0f3c8ce2e9": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003678",
          "object": "GO:0060070"
        },
        "2f3dceb67eb04faee174ce71d0bde8518225557f146dc68c60a799b19c9cbaa5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0005886"
        },
        "dc32f19c3b8fe3a7ec5bd2c0cc93bcee0269dd307e628c33de5880009bc1bf27": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030284",
          "object": "GO:0005634"
        },
        "70988059ac84c2f00c1911b44921936e093d304b1d9db64983f51b629e59bdaa": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:P49841"
        },
        "e935495520118f3f6fc73dd4d0fcd6971a57da58da1ebda79a5dc8fa8e4f3b6b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005041",
          "object": "GO:0009986"
        },
        "031e5ec071f117c5d9df503002ff95f5b62465d4c796ba5d9135a79738f95d1d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008201",
          "object": "UniProtKB:Q8N474"
        },
        "0fc278f1f3f1b8ee19788b89836394a5531e4fe96523110939f95ac30aba4885": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:7472"
        },
        "51d1e2e55e4650df74c4c56c8b861e280f59c71d96b460260b05e96559b1107d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004197",
          "object": "BFO:0000040"
        },
        "5c40398a6285e9850a5fa11c9eff46d24b40515339fed70adfe87751b8642b16": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005719"
        },
        "388bf56b466d58dfafa5382a7be89b9c79532e03fc638fb8688d4725e3b7414e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019901",
          "object": "GO:0043005"
        },
        "e8377024b2437086c8eeb35254f625e3d74f186ecb412d0ae2269e4f21c049be": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0070369"
        },
        "736d75b5610f8a3b70cad3e3f0f7eddcab3c48b9cbc6cd3d35f04c9d8356c24f": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0051059",
          "object": "UBERON:0001062"
        },
        "8025e9acf5881e3beccff82f8a1e68c94054f90025afadd34b886517f5627970": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001228",
          "object": "GO:0060070"
        },
        "6b02f1b5efe4196f3bfc4e8f16c995b3f5ce44038fbe3737d510943e9ded2de9": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044325",
          "object": "UniProtKB:P35222"
        },
        "dc469cd2ba40177b4fbc9d7f31bdb8007ed305dbc3cd70d87a2a680cb6eac605": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042813",
          "object": "UBERON:0001062"
        },
        "3fe1197265cebb8c1d471dc67e4b92072a3c59b7bfbb6e5fa486bc6af7159671": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004438",
          "object": "GO:0016324"
        },
        "817cd34827645f591e8c8f79892cd937aaed2a4ed63c539677cd89cc0c8c9524": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0031625",
          "object": "GO:0009986"
        },
        "8b395bb2660329078658fc3e3db37a92934c1f4d9b8a26109a22d6e10e02e2ec": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0005719"
        },
        "e22af5318b78e836c05d281272b65ff1bd36a5166196e6b5c03ea082604b3350": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "BFO:0000040"
        },
        "2b6db657170a5cf87d687a3d386953fcf423de0061e20a051560bedb2f487d9e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044212",
          "object": "NCBIGene:1499"
        },
        "64d166defeb6340297e34336926ddf8c5bdc23a5d248b3fac6f3b510efec9465": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005925"
        },
        "0a7a34e1ceabe492782ed0ac7cacd9b8aa77922c0a00b1082e39b24f7ff193e7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0032403",
          "object": "GO:0043234"
        },
        "5e73e6d045f2e017f4a6cfc26e6d6527dfe1fa4fbf9416d87522b7b243dc461a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:0009986"
        },
        "f2d4c68381695ce19f92a11242dba8ed4c1810a4b15df1084a013aa7209c6f80": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0031625",
          "object": "GO:0005654"
        },
        "02f91d95af6990b28b52ba1d704e2061644d1042027d4d741853a5c9572bfc7c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0000978",
          "object": "GO:0005654"
        },
        "b80e32d40aac759df40705ea93206cdd7d423278c19bb975aba38bcf2a309dae": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0050321",
          "object": "GO:0005634"
        },
        "2252ac36c58ae32966f5f63f0547890c6c355becbfba7dc7f082bbc94ce8b580": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005041",
          "object": "GO:1990851"
        },
        "4af19502093b159009d394bb0c3add2ad9fd14a1e60b7c95bacb0c0e2a5b3843": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019900",
          "object": "UniProtKB:P35222"
        },
        "ca7c43b7e515c2bf669f5166c5a00051a7246e78b067e0328ef99161172cd86d": {
          "predicate": "biolink:part_of",
          "subject": "GO:0034236",
          "object": "ENVO:02500000"
        },
        "daa5d24c1e90bcc6d36e2358ae4788fbc5dfd420c6fb218d2a462de0f8e102c2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001085",
          "object": "GO:0005654"
        },
        "73df1cfd08586bbc7b262220d11f5342aab83d79fe19f719e9bdbb7de2f1e188": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0016328"
        },
        "2e43c86999fede3c54b9844b114e99b4bfca00960c0464bb1fa6b662219bd483": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0016342"
        },
        "174eb384e28e6135b8e2d351ff9152aed0d22d1b4ef4d8641da9aaec18c0b44c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005769"
        },
        "327ac892f74cd24db673df48a0bba837d3eb504d0ac30e787a0ecdd5d18a7567": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019901",
          "object": "NCBIGene:7855"
        },
        "f8a234b60ca76e4f28dda7c92705e852c405940c02dc5306cb0766a13397e2b7": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0009898"
        },
        "8072c4c2ba7fe63ce61318a9482386ee1709b4cfc6713179908de2542723422c": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0016323"
        },
        "2dcbe1c4199209038b4bb223ec36712a78f3f32998a5811b8d44e9113356335c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0051800",
          "object": "UniProtKB:P60484"
        },
        "d641671229ea1e1d39ceac9ad7bba5c34bb2da614b55cadcd2b08f7256d2a47a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0005829"
        },
        "4b8825e7ddba6d3db0836b1fc3f447d6120bea53ea99ff846bfe645fa56ec498": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0016342"
        },
        "9fbbe1ac076f7c7a7cb78d1f154c79afd4f114e1951695320989ffb97005cfbb": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019955",
          "object": "GO:0060070"
        },
        "008e448c189d4e73ed23755b2b5655fa71d6f66fe7ee79c0b6650136879ca257": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0071944"
        },
        "a821256d4181e620db0e6ca2dc4b91642861fe2a6981cf00f4b025399ac78ee3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "NCBIGene:6907"
        },
        "0bb42ff78b72488b890a999314e0ef667a7db9f6bbcee7525bb4904c8e942867": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0016328"
        },
        "bbf3c79511748a9c3b1a87eba7513e2ec8e8da607cdd8558f0b5fd26af9c30f2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001078",
          "object": "BFO:0000040"
        },
        "ffc7fd43440f292e9a17c32d112fcec6e8fddcceee0176e1ba4888c69262988b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044212",
          "object": "NCBIGene:79718"
        },
        "f07fde5c80918f483778740e9e6910a8f920809fcc5d2ffb7389082840798d3f": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:Q00604"
        },
        "395f913e0361adbb6bcafce85f2094a68467d87cf7614e1ed5a9207affdb4042": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001078",
          "object": "GO:0000790"
        },
        "32b9dffd9cb45bf26a40957cdbc6bc0e007becbbe7242eb1ec75784b24e3a6ac": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004197",
          "object": "GO:0005615"
        },
        "f3c048cdae9866d0448397ba0355e71ec14bf34113d4c22ad2ae922a38be4281": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005886"
        },
        "ed2ea87f8966d4e66c8621d3b44d0249e3124b247731eb99cd0c836561627b37": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019899",
          "object": "GO:0005654"
        },
        "34b3311b191fdc5496a042e1cc088369cfc4b9c5ba4b5d6b2c8f561ddfbc58f6": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042803",
          "object": "UBERON:0001062"
        },
        "a89f9a0d3820451afc3857ea3ccb0fadd95db8603fe1fe7fcac6442c81669196": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019899",
          "object": "GO:0005737"
        },
        "101e2e3c0e23f3b88e28f2982e272a4c8126b11bca4729b2a101957dd07ef04d": {
          "predicate": "biolink:part_of",
          "subject": "GO:0002039",
          "object": "GO:0060070"
        },
        "f19489991e9070c38a55acfb1859e85cee9ba12f705cb189c50de373784a5512": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019955",
          "object": "UniProtKB:Q9ULV1"
        },
        "76bece829e2a9464a1f64ece6274bdbf1b1d7583d37b39b15d123f633d087046": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "UniProtKB:Q13467"
        },
        "c64706eed4414925dbb5b47712ef9d080513a1ed7a83abcd5e0eadb5fc7eeb24": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070491",
          "object": "UBERON:0001062"
        },
        "cced55b9073281a1d02d68bc87e283c86bd8e23c23e9dd54281be6d54a8cc80d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "BFO:0000040"
        },
        "78e61c4ec9878d171c4be63225baba4428f608e20d971ec2066dddb751e36b78": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005925"
        },
        "4b4d974db16076188c05ac8b6fc750a7bb34b435998493b08b7878096e5e5c21": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042393",
          "object": "GO:0005876"
        },
        "2d5f985831f3bbb3d0c45ffcb1784bca042cfc9a3cb00a6be48e53cb9507f787": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0030877"
        },
        "93a40bc0777ccd88cd00409eabc4402d26b74e7bca7db9b0e96cbf21a9895320": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0000978",
          "object": "BFO:0000040"
        },
        "6cba3f9a1c3dc572e47a7ced0a74e4933e75e0a725f1e2515f1a135bbd7710ef": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0031625",
          "object": "UniProtKB:Q9ULV1"
        },
        "c06d2c6919cc6918b07cf5e70804335076ff2c6aea76dcecd33841bd77c2a91a": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005913"
        },
        "6dcce33153c8ae527faff1f74b6913e0d29b0bdefb2d71fbed4311e12b4c8ab1": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0005829"
        },
        "914beb20e621383533d71e7833b281d9a80ec8e34fd97cdb081e813b8b2ec61f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0030877"
        },
        "6ebb07586d013da95a3d763810ca0354373760765796c49f07a4420890070982": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0005719"
        },
        "c9d10732b43fb8e22d583291a2299e77839c6136a8c51c3d0cfbd6c8d54a5f21": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019210",
          "object": "GO:0060070"
        },
        "24e1608ffc11c7f3fd8af5f8c39ea8187e4e7b129d9babf04f9135e4ad35644f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0032993"
        },
        "0968a6e7539f9492c913ed0c895e8fd1bf9502353e90df846f1a25f968664a93": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0048471"
        },
        "03a5f0a777c7a3f28700616c65c3c92247acac32e8ddf361b9b23a533d5fee1d": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:4040"
        },
        "87694105e3615698a975c3f7f90dde1b58ee61e5c1fefb71f57ae3c92f0ee7bd": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0070369"
        },
        "9fc10c73fe40d729000c11ce2fc25ef2f62e9de7f6d0be056fa3b5926c1590e0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045295",
          "object": "GO:0005737"
        },
        "827fe5366f11c7baaed1d60530fd5d3579cbaa35c9acc3c630fd54e8801de5a1": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:Q9HCK8"
        },
        "2d79e2cf4f90fa6e44f4541e114eaea8dbb37f7ac547b45c83933dccb75dbe85": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0005886"
        },
        "ca744be81c5ee6a442619d141c0ba85d9c28b779b42514d8d3f0de1490cf4d33": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042813",
          "object": "GO:0005886"
        },
        "cf1e5f7a985167a61408eec19d85ab7186c7c194da56553e918b93250e41e564": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001077",
          "object": "GO:0060070"
        },
        "249bf9864aecfa6a1f29031d00a5658c5d37ce157f29e321e661173a1f1ef05a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019955",
          "object": "NCBIGene:8322"
        },
        "2f706962ded1600643657b5322d90a98f8d253a8651348d976a8ed70feba5f98": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019534",
          "object": "GO:0009986"
        },
        "fee20f473e248b09e439c98b96acee2149e7dba84eaaf6f062cc6d4cc6dd14c8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0010997",
          "object": "GO:0042995"
        },
        "574b2aca211a3f1ec276e51cca959a7a1ee1ac8b644e686f62d4dc4fb75e613d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0016328"
        },
        "759bcd7252b40822d8a1dcf29722909f517d72cb05ac68fa57e2f1b4912eafed": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "BFO:0000040"
        },
        "3aa38c300c1cf234dfe60a1aae1f541b78fae288d53133f49dab4a95bad67882": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:51176"
        },
        "f891878e652f6219bf2cb2aa4c9ee41e48a7ca77847f453ae7fc0c9f2dcb33b2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0031625",
          "object": "GO:0005634"
        },
        "d7538319c2c92e2a0738fed0ca425a13c998fe28a769c8a288dc698519fd320d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0005925"
        },
        "5112c1cd98624a6b9e1440997eb777812dd8f383a558f85a92b011141d6bce28": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005125",
          "object": "GO:0005886"
        },
        "a3906a373ed26c1981ae5615da35d9f30343ffd2a740986db2c7a624acdb63d7": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003682",
          "object": "UniProtKB:Q9HCK8"
        },
        "249fef14fb5a6f7a1687656f9c1d2b21eac7887e4c37fcec814355a91b864251": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0030877"
        },
        "12ac187885b6ecb5e701a75da0107463f73a6c2864906c70f8414f00aec76cb6": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:Q92997"
        },
        "d6472f78513021e7cd1035d563df35e08c38fd37eeafa037b1a2977e13974f1b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042803",
          "object": "NCBIGene:8322"
        },
        "fccb94c37f47252139d4934f7ca74fcef02701254b0d2b34345522122e895098": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0070062"
        },
        "58ea7765db42c173cf56788921fcdb965200f3da30c6fcfe6605a9d48ad47886": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0005634"
        },
        "19c0b30569530b03b50115711456ab27feff339f22b90be9087262726cf76777": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0005925"
        },
        "ae5088b00e151ea699f4325790e0dd95c31e6a97fbee2bf30a24ef12be3f9ffd": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003677",
          "object": "GO:0071339"
        },
        "bb1bd2d4371e84c18218958caea843bc5a6a29d1f66b81753e058e223a9745ea": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0071944"
        },
        "b8ceaaacbe5fc7a1b6da7cc61615497c12744d7c68a4495dbf23a533460e74e0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008201",
          "object": "GO:0005829"
        },
        "958000ab30fee96cb645da58fc62efa2190c9bddb6a7b98b4e16350b92773225": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019904",
          "object": "UniProtKB:O60907"
        },
        "d130c13b04c285a7ffa3f2f8008437233c5a4fa7f5fee214341305e2df1d2991": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042813",
          "object": "NCBIGene:8322"
        },
        "2d208b2ac0ab65e3a6214b43136be27fc49172f85b43215e0ba49b7b378fc137": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003714",
          "object": "GO:0005876"
        },
        "dedbcfd18221c2781a68bac36c8015122000aa48d1c02965b40ac9d19196509a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0010997",
          "object": "GO:0005634"
        },
        "7e9175ce748212f4b43b27b0c6ccc0411cee30f92f3d6505ce4c4d14e316cfae": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "GO:0071944"
        },
        "9a5e0b1232d84df010aa09a50d2b189466bc482ac4fd511dd5e01ac2b472d0f6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0070369"
        },
        "a14bed34ba0f4524dc37feb1e136ae5c019018fec3cd5cd4c948a1b34c5ef35f": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003677",
          "object": "ENVO:02500000"
        },
        "eeb63bd4db6d66d697271e9e2ae14c188e563f8296d1231b6edb5c2e788d7a2a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003682",
          "object": "GO:0005634"
        },
        "a2d2caea9790bcf95547116ce249dcb147b4051e40f3488653bf2fa73ebeed48": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019534",
          "object": "GO:0060070"
        },
        "914be9d1e4a9389f9cb17bbc1a8f4aaf7a953b5bc787011501aac3e361d610b7": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0048018",
          "object": "NCBIGene:7476"
        },
        "3215eff8814d7187127fb21b2f075968e75039cf0377dd3b7dc2097e9d696725": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0070369"
        },
        "e9a0228b94d5c87c789e4cf7b0dff80adf0a79feca60558ebf0787fa3e4d8e6a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004197",
          "object": "UniProtKB:Q8N474"
        },
        "a8604057dc7b0bb4a4d2f17915f19a711c6b8d764827b3310745df47a609b724": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:O75084"
        },
        "156c1855fbae11b44be799eb902e6f4f5196c51fa25d4ac7a82c4175e44fd753": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008201",
          "object": "GO:0009986"
        },
        "21b16ca78d9b9900ce892d5a687e8da032a88e7484abdcf070b77cfab3baf7cb": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008022",
          "object": "NCBIGene:6907"
        },
        "c3feab007d6ab8f2ce0e9330b6dd0ff9d95c7e75fe4eb05a771df2c6ae182466": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005938"
        },
        "bd5c30612c857888e82fa69fc36a6b9e16641ded1034c7a98a94158ac5e36069": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008134",
          "object": "GO:0060070"
        },
        "ea3748e8c5975c8ae583d4cf84ee866c85d0d19479bcd98f099b88b500f51353": {
          "predicate": "biolink:part_of",
          "subject": "GO:0042813",
          "object": "ENVO:02500000"
        },
        "bd7083d81281338ece72ea87c2e554f8fe66660c4585fbb1c73c00e1430f53e5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0005737"
        },
        "1a1bf725baba8ba04ff6e2dd97fe536e02952e8598fbd47a78f5cb021621b960": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0016328"
        },
        "8f772afc132e37be09f5223b04ab623b8c80edf0b51a4c5287fa1539cd8c28ab": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:Q8N474"
        },
        "0a3e8c1ac8ec0631c3f375ccb1133b940f74af0bf67412bbcf6387991d952785": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0005938"
        },
        "95cbdbb7457014c567f7136b9f6788ca5951879f6287f08d6306383f264d7410": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0005829"
        },
        "35fb8f8f944d397da03bad872e720b4b2371e5a45fdb04e3b043927832e9a73f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0070062"
        },
        "bf3e3fd5314a570bcf672d2926c5328293df0d71cce6639d1875aea9335f7364": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0034236",
          "object": "GO:0005886"
        },
        "d07868d26eb14056a8b106261881670a7811841cc73cb4f477314f4b9986aa67": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0016323"
        },
        "76a618fb1636438fe135b12b148799de1b86c36a40ac87321191a82c8ab3b955": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008094",
          "object": "GO:0005634"
        },
        "9b41ca2f80dfed7f0009600b74bcb779f00f03b7f5a89e9daaaebca92e97fa63": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0030877"
        },
        "b5c523e7699384a11410c2b9c4907b7f9b6d89f52e8f3ad1c6a05f3ca22b9177": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070016",
          "object": "GO:0032993"
        },
        "9b37d7d977e756c218e736cb1569c3d51c95c30a51aa5a36f31ba25d64a400b9": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042802",
          "object": "UniProtKB:P60484"
        },
        "095356c438d24aafd1c92f78507ab5c8d74ae15c38ef187f4825b8ef83ad2129": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "UniProtKB:Q92729"
        },
        "53252d54f55c47aa64ca38b07b37b19d1752bb4e58fb3fce76784e791b0a9abe": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042802",
          "object": "UniProtKB:O14641"
        },
        "1e810ac30e6d817f1d1ad05dbdaebd5afc9f91c0845c7847fdef7a211c308dc4": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005125",
          "object": "UniProtKB:O00755"
        },
        "57cf1b21ca606e1ca45f1eda85959bacb8977f1f397f4b1426a92fd84a74038f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "BFO:0000040"
        },
        "22fe121962e5bbcb8514805986405b370742379648da48cef5a1dfb696c1d45f": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042393",
          "object": "UniProtKB:Q9BZK7"
        },
        "207fe3a16a279227c18885653022e6bbea31c3ef86d5b1b18b41ff1814e7eceb": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004197",
          "object": "GO:0070062"
        },
        "c9787a63749612b341dea34b8cf1d8a5fe5b716f3aa90358af262102c1242b28": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008134",
          "object": "GO:0005634"
        },
        "90fe3954d08b1b808de39cc53f1f1e4c0db8ee1d7adf97063b59c6f1123b7bd8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "GO:0005938"
        },
        "c269cd86e53ce23b791f7d88669bd58192bf7ceed14d6d5ae6a316f9f569e7b6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005876"
        },
        "5358f7bc59b031f5d82db4fe50bc0c77009b0387bd0bcbff9554d609b246335e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005886"
        },
        "f2be91438973e4ec4c385231a60ff7655ea2ef37d577c388265734e910a4c3c1": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0005829"
        },
        "0329052383cca2dc88e874999529e0f90721db760343c417acd8620075b4a22c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0004438",
          "object": "UBERON:0001062"
        },
        "dbeee6edfc55cc8659a76e207e8ddd6b217875ec3ab8a36950caf132b717e829": {
          "predicate": "biolink:part_of",
          "subject": "GO:0043027",
          "object": "GO:0060070"
        },
        "446468cc071a29274406b18f1e1e45376cd68d92f62f292981bfaaa3f842119b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0017053"
        },
        "592800da98f55e7993467bd7289c75c910491235a80b3754f4bf285c11b3eca3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0043027",
          "object": "NCBIGene:51176"
        },
        "309465e9f4e8e62e2a0650741714abc69e131cc6306d059c263c42d097ad69b5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0070369"
        },
        "2b469f1594e3c3fc6325c48e0bf49f31940155b819e62b97abdd9776bcb0d13c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042802",
          "object": "NCBIGene:1855"
        },
        "542fee2bd37b25abdd8d3a6a3ed411d8055cbfd692ae601ee1dcfca92d1c214c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004197",
          "object": "GO:0005829"
        },
        "22b8cdaccee147f8b5e9be4aab989d92e32acfb8bd9242df428320b24c17c80d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042802",
          "object": "UniProtKB:Q8N474"
        },
        "10a7aa88c29189e777471dffe586df18c51eaae0f52aef13bd33d7885d118b12": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0016328"
        },
        "d99196573a35d53e03593b5a3c33587d7d2c9195a266f3e9f7a0941020dcedfc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004725",
          "object": "GO:0005634"
        },
        "706aeb241489ceb47f6935dcda369a8baf046d5633a72a079b2bd5ec87c42a78": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0043565",
          "object": "GO:0005634"
        },
        "24e881b445aee0e34951893986bf6c00f8ebe9106d9826e02847e4819d36e0df": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042803",
          "object": "GO:1990851"
        },
        "c03739cc131db4d35c18462a14b04a68a88b01d76d3d9cdc55ff026e7e090c19": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0070369"
        },
        "3b4d921dafe4d14d8def316a2e4d86a5641abd0763892a8a5d772f15a7863b53": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008022",
          "object": "NCBIGene:1499"
        },
        "65359ed343c25ccb26db198f4bbc2d3c65b53d5f22e9b1bf2c2a26ea94a47253": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0005938"
        },
        "5babd8b5669eff55fd48ac27a4a8a917237dfc44bce1b73993ed2e84752b2c5e": {
          "predicate": "biolink:part_of",
          "subject": "GO:0008094",
          "object": "ENVO:02500000"
        },
        "f746fb2dc2fb2be7161c577550c991a7591d8b687734b937e9ca547b1469bef3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042802",
          "object": "NCBIGene:5728"
        },
        "a6d91712eb6317a106040c0150980110e1af3993fb91407c8e17e5012d3b1eda": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019210",
          "object": "UBERON:0001062"
        },
        "3a20878e26ce78743c3320b58f60f654a5794daf7b13e7c04476495e61abf73c": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:5728"
        },
        "9ffc9ba1954040df66bc03778edb78c4774a4fc874917f377574fa85af19af0e": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:Q9UP38"
        },
        "d951413ecec0368f47d59a7b257e31d307ffc2cffec17e378e5e0001e1a0f3dd": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003678",
          "object": "UniProtKB:Q9HCK8"
        },
        "113034d6f2ba63360847c1bbe62ba16753df9bdb49c8ada1c1fc9fe65e784321": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0016342"
        },
        "fae7ef36e8fce6a78ce155f2b83edfb6a8564f3cfc4bddba6101f3d2fba50fcf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004725",
          "object": "GO:0005911"
        },
        "60ef99a5de23f87f0a35797e93dc4c32157071900be7b55d45d97a5e3b08d6d3": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070888",
          "object": "ENVO:02500000"
        },
        "9b371fbd8d00c17d3537055b7c693d7e72001cc8e008105b590094cb682c1468": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1904928",
          "object": "GO:1990851"
        },
        "e9dc5deee9e83b062574f0201b57bb4e253d12e2b589749d052629753e296980": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0043565",
          "object": "UBERON:0001062"
        },
        "3b82634fae54ce189d2ffbea51afaeedf83980e0460aa203dccf8087cf4e4386": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0016342"
        },
        "61a58aa8ffc29b68e9951a91efcbd495f2f6801234e6076a5ef222c4512c1990": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0005925"
        },
        "3418967ecd43458de5d8e9c0a9ef751452cd6b5b5e3b124bbab31ebfe3fd7e9b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:4040"
        },
        "722d1c00790f26269ecbd04fb54197c4e1f2a21447aebba3aab6167d528da7dc": {
          "predicate": "biolink:part_of",
          "subject": "GO:0045296",
          "object": "ENVO:02500000"
        },
        "320bc1d18b51d816f150fb9e158ee8a3babe2a63cbcb98635ca200f8e21b7fb3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "NCBIGene:7976"
        },
        "56870b0f0262060bcfbed2c28a3e4a84b0cf50455f7d6033516bf814439769d0": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019903",
          "object": "UniProtKB:P35222"
        },
        "75f41f939378682100194e34bae1b28d32adea5c5414554e30e0a89716827fa3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008144",
          "object": "GO:0009986"
        },
        "5b00c2b82d95470f536e5192f122cb6dc61dc7a6d921c1a0df3e3fffa034d51b": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003682",
          "object": "ENVO:02500000"
        },
        "3a1661eafcdadcdb786ce38860521ca6cb606330b2bc9cba5dd4d6c648f10110": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019900",
          "object": "NCBIGene:1499"
        },
        "cc80ada6642b937bb6bf20f3449da99e31db9167a68190177f400c883ba19e78": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0002039",
          "object": "GO:0005737"
        },
        "7a863539c069c8fd01f1bcc9db5c98c189580aa3882eb4653a5418da5e8d3ac7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019901",
          "object": "GO:0031410"
        },
        "562dcfcad0fff9767659b716fd87dc7bcc589567120cf5bed83270f56fe17042": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003678",
          "object": "NCBIGene:57680"
        },
        "59a0cd08cb4695d33b61f0a97ae18c374b8f03ea3989ed4c62dc44c8b33ad116": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0016314",
          "object": "GO:0042995"
        },
        "badc345dd3cb703245b8cd7d4796ae6151cfe5882b6b8de52184d3518a40c8bb": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051059",
          "object": "GO:0005813"
        },
        "4e1dd3f0bc6b78c6c4db3a2da0fd5a01eb3b5fcf479c0941e88d030abfb809d0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019210",
          "object": "GO:0005886"
        },
        "56bce9049085cb9211734ba6a25f4b5683eafab1e00652b652952de05339089b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0048471"
        },
        "3ffc4ff72b0836a89351b58b8642a7835da8792ea7b0917f161082eb383ea338": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0009986"
        },
        "13d0c4e476069649e12a83d569ef7db066f7c278329bc3db230c187c83034e8e": {
          "predicate": "biolink:part_of",
          "subject": "GO:0045294",
          "object": "ENVO:02500000"
        },
        "a962893e4ecb0589d9d92ece4c04b7638c9b613a7f29ddae4aaeb87c3270f77d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0048471"
        },
        "218ff60604d46fedfa23b1a4a8852e9fe117e6e8c800931c34057084105155a0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004197",
          "object": "GO:0009986"
        },
        "3b807d039eb523a635ea353034c146e196d9e91788e56f77bb372fb8a0c3b8b7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0005925"
        },
        "9a0e2a208893669177ec52c8cef67c77d40b6294729a629ad87da0f2a2b525df": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "NCBIGene:4040"
        },
        "6a5862733ba3b56e4d2ad67e9454e89aab54a1ebbacae20de65c10453b19196d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0005667"
        },
        "8577c123ea0f4382a1d03b615a43dcd1fca3cfcac0443757f6d6d010e6e31983": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008144",
          "object": "BFO:0000040"
        },
        "46246f4d893571c9ff724f817db906313ee42a7382a18f982cfda3e07d0492c8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004722",
          "object": "GO:0005654"
        },
        "3b0fea3f4bc62249869f61c81bb810cb32c0760292ee98c810dbf3378dd571bf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070411",
          "object": "BFO:0000040"
        },
        "f0e0e2d3aef783e612736f685871e10aa8d94b70896c5441702620d734573ece": {
          "predicate": "biolink:part_of",
          "subject": "GO:0044325",
          "object": "ENVO:02500000"
        },
        "17614005dc5b4e5208539d0ed4a5b4090b7da7a3c1e39fd621ec38d836d09215": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0016323"
        },
        "daf7706c35af323074ce653c0e12bd24d197dc937ec855262969131bb8c45df4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0046982",
          "object": "GO:0009986"
        },
        "11fe663f0547b9c9f9e99896511c2ab6e8b3e15e4a6c0c4e292d403ab5a98313": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019899",
          "object": "UniProtKB:P60484"
        },
        "d512cf6ed09bac132efc71390b71e25ee1620ec55533f3b5d5c6a9344bceb9cc": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0005913"
        },
        "781631561662877f751d157898ddc3a1e9de70a2e92a4142eb6d8f31d2800f87": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0031625",
          "object": "GO:0030877"
        },
        "adda4c38a93013ace596b6998082b9be85ae53d5c9d5f91b9200b98f42b275f4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005737"
        },
        "9e168cd3b8ecc13aa8828a56e7344d0596362d586fc517ca9488ea35902c058b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0048471"
        },
        "631b3b2450f49937ddbcf1761f9c039ebbcc3e09788cb7e4ddc444fa3f6be31e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005938"
        },
        "c9a0049499d72c7b7ecaf30dac5c0cdf4e8ac2a88138ef73b3625a215bdfecf0": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0045296",
          "object": "UBERON:0001062"
        },
        "a5cb01c30a03efb8614e1f7a22aa7f1944ddeac8308befc092106263cc4b253f": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001078",
          "object": "NCBIGene:6591"
        },
        "683529e219bd21a37bc4c66293069589b6e146bccfa8a4937c2181fc1f8be926": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0017147",
          "object": "GO:0005794"
        },
        "837264ee74a774e3f1af9440e9e2b2d27bca7cb9b7b6493276fa8984315cfb67": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070888",
          "object": "UBERON:0001062"
        },
        "52a9a6403771618cc9e5fcc218f939b681ada8beb7b85013fe60023f685f972f": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070016",
          "object": "GO:0060070"
        },
        "941546d78e161ab1947aa5ba233e206f17c120bf66c23e5e5469936364180a1b": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019955",
          "object": "ENVO:02500000"
        },
        "b0e462accad3ba75c5a821f02a8db9538da875557e9858963c8f08ec837f4c49": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0000977",
          "object": "UBERON:0001062"
        },
        "e6b94dfcd75edb372dedc2b9d4c3752bd8c989d2d85ca968363adc305c15a6ce": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004725",
          "object": "GO:0005886"
        },
        "361deba25070757d32965268a951cf4234c483971ab5f5ca5194fbe2c5eb8b50": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005524",
          "object": "ENVO:02500000"
        },
        "7c3ba91c49990324329adafc1e074bf3d6b94d2752aa5c9cd0bd56328fba134a": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0000118"
        },
        "372e2c88b50b3fedf4c2116df7c9207a3a8d81fc26ed06d46107ce7c86cd7857": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005737"
        },
        "c9fbf5d6fdc50accb42abe57850eddb76061cba533ed8f3061d1744fa093cfc5": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005813"
        },
        "b05d22fb8d6911d519df0f15a918a131fa889c716d9202eb5a0bea35db42de9b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070016",
          "object": "NCBIGene:51176"
        },
        "929d31717d7b3b352e8fabc95b9a17c1c2d31aaf637a1c9023412477f01fdd6e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0005913"
        },
        "d0688bd19f235a24fb8d8a2c743c2305ab4fba5651d6d0f28b8919b9b9547516": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0050321",
          "object": "NCBIGene:2932"
        },
        "4464d09f4fd8cf74f86a58cbb028bd299270665e384485425e3c3276d0db8bf4": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0070062"
        },
        "56167763118e7221c4db9a5d65295e7271d7596838f8468e5b3626149f7f4c1e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0030877"
        },
        "ec81fb9e33b4bb42a39fad3157207f628416e2293310fff0a1812ed773802648": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0016328"
        },
        "4d9f502a46c9cedbb7b37ee16a5bbd0a19d8b6d7430c56d3aa25d6169dde2a0c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0030426"
        },
        "64dbe316429596387e1775560da9d43b045fc20b13ddff6c732db68bfd8ba4d8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0005938"
        },
        "862462e364fad411229a22d9ed97b74547b8d2a8ec35e1d321317502026eb6f2": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019903",
          "object": "UBERON:0001062"
        },
        "360d0e0a7a0aed1ad094cc51491ae77bc243c8e7ca70d76e2cf86f35c0ddf35e": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005041",
          "object": "GO:0005886"
        },
        "9f4e028160929db4a96b3bde5da88cbdcd927e92ecde7bc71894ec63b00e2419": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0044212",
          "object": "UBERON:0001062"
        },
        "edcf5bb6b8df2339106b3786123b803197133d343862781b1936c0790cee2de2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0005654"
        },
        "31debca9e9edf5bfaca351c4c46be56acdc772a97655324c80462ffce63631b3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004674",
          "object": "GO:0030877"
        },
        "9df9d691fe9f692c466647ab73884edee1984b3243a7d0f20a2e1765014a9a29": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "BFO:0000040"
        },
        "3bbc0814d17cce1b68e5ac991c40bd39acfdd9303fe3e3856a534760034a46b9": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004722",
          "object": "GO:0060070"
        },
        "6000bc22e8dde9d5b8bd758649600515d17aba411db083ddd27c9bf57ec118b9": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019901",
          "object": "GO:0016328"
        },
        "85af3bf7e24369c2fefa5b83f6cbeca0e64c36c3c5c408f98ba9f51aaa39f5bc": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "NCBIGene:2535"
        },
        "80bde0b079ae261c76d9b82d8677f48b5c36615f48aa10bf0cd3459263cd2a74": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005829"
        },
        "3034014b2a44ba143977892cc5a5ce86308f37948c68fbe751ec75f63e79c58d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042393",
          "object": "GO:0005667"
        },
        "54cf6e2438ef3977f6e745a06a70a5174d5c08d35fec89e45dd21ae7f53f1f18": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "UniProtKB:P49841"
        },
        "0dcc9d09c328c3f9e9f5df5baa9bcd69745137221f644e6b5c481de997b2cf0b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0000978",
          "object": "GO:0005730"
        },
        "f78c9f6908e794b6df73deb787ae1700e2c3bb82d0002fe5e259a7d5614e193c": {
          "predicate": "biolink:part_of",
          "subject": "GO:0005109",
          "object": "GO:0060070"
        },
        "e6dee221f43ec97c11e7d216a826c738ef48f8af69bcb5e3d4f1ab5dcfaa631c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070411",
          "object": "UniProtKB:P35222"
        },
        "ae84a18795683886b1c5f88b0d8015723f745dcd995e3c0ffbc6916f185e1163": {
          "predicate": "biolink:part_of",
          "subject": "GO:0000977",
          "object": "GO:0060070"
        },
        "1c365fbff330da73b66a1108de6771325db74184feb5c04178421365024c1339": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001085",
          "object": "ENVO:02500000"
        },
        "3744aefb910e12ab5bb9fd3902d877e1b3cac26984a592779a78173bc15cc46a": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019899",
          "object": "GO:0060070"
        },
        "fc5ea6401390c00bd13a2cc968af1d249fa4fe8b8e618fe88ffdd2da5bb14bb0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0010997",
          "object": "GO:0005654"
        },
        "a63e22fc5137d406d827b4f574754d494f3d7cd493ab96feb3603e6e6b6632ef": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0003713",
          "object": "GO:0032993"
        },
        "0b94b2aff6fd950671db56b56113c452a30420af7cd242572b0052650f249375": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0043027",
          "object": "UBERON:0001062"
        },
        "fe91d85c067cc917cb60b164ab9b743676498c1c160ec52d5cf814b767f97fdf": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0050321",
          "object": "UBERON:0001062"
        },
        "ba9209054ce2213555cbebdd8fbfb17df5920526d4319770b98c521b8d83ef38": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008134",
          "object": "GO:0000118"
        },
        "70ffa918bb1fac71e0d838a614b78d39d8d027a89e9884f427d95e969e8c8628": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:P01106"
        },
        "4dc073b00499cd02670d47d5ae8ad9f2e7d880cc702047f3a234bd847798dd43": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0043027",
          "object": "UniProtKB:Q9UJU2"
        },
        "cada6c7b9168cc667fec73d213f48b211438d7457f8acd10c40ce08791b19e20": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070742",
          "object": "GO:0005737"
        },
        "3f8d587df8069ca35c9a87a81618d34c90cae006f1ed7137c4050941991793a7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051717",
          "object": "GO:0042995"
        },
        "e30a29b4c118b69f694a47e274d536a80c1272c5b9184bab0d383a8d3afeed3f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "GO:0005719"
        },
        "134d2f5dfe967d88819778a2e0e8c14e7e7431d0271ecef277c448446bbc7547": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004725",
          "object": "GO:0005737"
        },
        "58155fcd076d6a8fed6d561f075d17828db0991bcfbe4d1deef9c16e5ccf9849": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004722",
          "object": "GO:0009898"
        },
        "953cc69a6fa17eb9d78275bd6b85f237586f0f182f0def5d0464fab7b6350647": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008134",
          "object": "UniProtKB:O60907"
        },
        "4efc0ec14d85a2974a60185bfd4a516d228ecb784e46fb04aa8caf2b53e56a12": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0070062"
        },
        "aec750451074b03bdc13b7d4e5be2476476db2b1518c7e4fe34587a8e4ac8ab3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045295",
          "object": "GO:0032993"
        },
        "904696b01a53c3f5cb82e2cd51f57413178fec9054e0d68126095b6d336e5469": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008134",
          "object": "NCBIGene:6907"
        },
        "89161237c2db5045c942930e3ac74e5e2513e9d9160a40a8709c0e2e3af64fba": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0070369"
        },
        "572cbb9c8846c29dd52b712798c381e50e009fae90854606f43d2729156117f5": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0005938"
        },
        "21516fe0af18c47cb52e6b8077c7c8c2d0d53f690eb995f4f98aeebdd6216c44": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070888",
          "object": "NCBIGene:4609"
        },
        "076e9248b768d791c08fce7d11d5fb6088966a685493aabf1db7f00a6bff7f6b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0070062"
        },
        "75efd50c88f168d2cf5c1a6da321101d8314ae5a9e859d08eb1382ebe557f5d1": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044325",
          "object": "BFO:0000040"
        },
        "35ac7c0d322b9ccc59e3b440a204d08887d0bc35f9c20470f73b6681b80491e0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0043027",
          "object": "GO:0005667"
        },
        "4741cf20e90836e8e68b4f3cc796579c23942df9eb02cbbbf6a2460b93d2e3a2": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019899",
          "object": "GO:0042995"
        },
        "9d24112fb7bc1c22beb1fc9ef9803c5e60c8cb2e2f05106c2138aae24ef8a79b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "NCBIGene:6422"
        },
        "e33491e4aced09e350e72d184da0467de3d7a159c58d75e1f109555c565393ce": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042393",
          "object": "NCBIGene:6907"
        },
        "7c34a8f855fd1daee0a82cc044aa7d7cbbce37379f95eaed404e77e8eabfab50": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045296",
          "object": "GO:0005886"
        },
        "42570a54c2457f4e56067aa12acd62c063ecb03317478667214523a38bbf99b7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030331",
          "object": "BFO:0000040"
        },
        "bc2450aa87263119fd954e87ad0ed3f7c21501e76ce4add3bfc4f53ef4a5cad0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001228",
          "object": "GO:0005737"
        },
        "aade5a8411172f1831630f65630067f80b2db6b909ddd0cbb37990f0c1f13972": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "UniProtKB:Q14332"
        },
        "dc215d574bc1c175733948d6491ee5a8b4dad0ccc260a80b77bff3dbb8d22dbb": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008201",
          "object": "UBERON:0001062"
        },
        "8dc8732b82c2dcb34021a27b8cb9475f451fdd7d94b469be1268802c35761540": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0031625",
          "object": "GO:0005737"
        },
        "0ef102bf8f500c227c277aa1582ec6f7d54715bffa0156846e85678cb209d74e": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UniProtKB:P35222"
        },
        "ee526bf5974f405095b4c6d28e9f8fcb3fcee8a49c95b4c5f3e228d2542a0643": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008144",
          "object": "UBERON:0001062"
        },
        "4f0552dd1c05c2929092fc7ef48339c6bd8072306e2ab2e3a295e750aa2b903b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070016",
          "object": "GO:0005634"
        },
        "9db400250e09b7d55b18751a2617ad863619987bbb21a3ff7c2163c78e8273ce": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0045295",
          "object": "UniProtKB:Q9UJU2"
        },
        "5b724fde2440a61ab227d78bb8abeaa1e1fc7c83678f05d995d79afdd3b617ec": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019901",
          "object": "GO:0060070"
        },
        "b797012ec9f0794d64be74e455280250cacc43f9856499bf83fd8f55f5a74e41": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004674",
          "object": "GO:0060070"
        },
        "c97c27f33aba64950932138ea017d9eba03cc7adef3641f8092f01219e0b34ea": {
          "predicate": "biolink:part_of",
          "subject": "GO:0042802",
          "object": "GO:0060070"
        },
        "2e8e0b86fec5ca568ddf60fb2acc556ed29aacfb0903da0fd5627068256c01fd": {
          "predicate": "biolink:part_of",
          "subject": "GO:0048018",
          "object": "ENVO:02500000"
        },
        "d72ce32422478129e9f0cafbab9215c1c92b6570128e61e218e197aff01b8fc1": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0051059",
          "object": "GO:0005737"
        },
        "6154086bea6c6d1ae4adec054ccbaa562bcaff90599fd50adaae819ea2753e65": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001085",
          "object": "UBERON:0001062"
        },
        "854cf3eab4ce0957df0c4784725c11a86aeb11f4708f1297ae88ae1ce145758c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0005886"
        },
        "344bf1311a2de0b4194569b801bee0dd7dc90a655611825f6023f4c646a30f5a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0070369"
        },
        "1b61b09d7e469b18c3b19879449376f0c97c9f2098541e398aab0bd594726322": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:O14640"
        },
        "1dee64184fb5582556b937bf370b3a9b61c68adbaa69d937b236d2a73d381be3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042393",
          "object": "GO:0032993"
        },
        "2af36693d884902d30b9e603e1fef38c79593b68c1364bf7fd3995e71e28280a": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019210",
          "object": "NCBIGene:4040"
        },
        "3466f6449a90beb8c7e2bc00632ed5ca46ea99e1c32a72d0f3bec676bdc5cb1d": {
          "predicate": "biolink:part_of",
          "subject": "GO:0003713",
          "object": "ENVO:02500000"
        },
        "a7020f1c7792360a8ed445de8f110980aee6162cf40a5907e3ae2017362cbeb3": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0005109",
          "object": "UniProtKB:O14641"
        },
        "27bd3d299bb8ab4abcf7e044d880cc40a64484aa821c0fc7f02a270cae1e1ecc": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070491",
          "object": "UniProtKB:P01106"
        },
        "6686ea0d7f0da4d236cbb862ecf89603a901b84e2be9e894aed89e2666817fbf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008013",
          "object": "GO:0005634"
        },
        "b96d5f3f0cee7d1071015ace18d0efffce420401a22226db9ca203dc9e7e4f20": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "NCBIGene:7855"
        },
        "e670deb5be67d6a1aa20c1f7962aaf0cb0c0795cbb5766c473252d804c27805b": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030284",
          "object": "UniProtKB:Q9UJU2"
        },
        "f526bcc7ef39ca699c2cb86318d4eb119904c5faa76490187b4b9c7e3c966aa8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0032403",
          "object": "BFO:0000040"
        },
        "0acfa5039d6c02e20cfc35f678670d2bae6cb9ced9dd602125efb1e5fabb7a6d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0005829"
        },
        "a7607c3beeb54dd0fa66a67e59cab1b5cc85fea2d6a3ff5c0df3b1e0a7e69a7e": {
          "predicate": "biolink:part_of",
          "subject": "GO:0004674",
          "object": "ENVO:02500000"
        },
        "db457bb8c8e6ea0a837694429233ad58d503d6d8d8f7a1d4d789ae77817ab0ce": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019534",
          "object": "GO:0005769"
        },
        "920a8e63b1c64897b2e4e0749f4295d412f3f83afe4872b4d0cf7b6f0f9e4db6": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019900",
          "object": "UBERON:0001062"
        },
        "cc9a797a48de302a855f8df5628f387a2836da2000eeab54f105724b5e7c8797": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070412",
          "object": "NCBIGene:1499"
        },
        "7c8276e53ac4e1fe2b80dae037dcede5c0486714e3dd8ee958f4e4ff822bbeb3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0000118"
        },
        "4b5341edb8686a27383e10b5730140da21acd120b78c9b436d72d269889150c6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045294",
          "object": "GO:0005925"
        },
        "6fd838ce2f603f52064fef50f3986ffc9099be4549331b159d19279c5416a0b6": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0045295",
          "object": "GO:0005634"
        },
        "c4f94c7ad3a757b9946f42e70f70a1c74ce545c41dcc84c7cac396644da52f8d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "NCBIGene:51176"
        },
        "fbde202d66c53d630483a3f942a88129604324335bb2e1932dd360fa1a99d074": {
          "predicate": "biolink:part_of",
          "subject": "GO:0001228",
          "object": "ENVO:02500000"
        },
        "f944973cb3f1e86fb33656f09a70d54888f9899359e814c7eb57761641904a6a": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008201",
          "object": "GO:0070062"
        },
        "06a6a2befd9cab065973e95426377850fd5989ad92a71ddfa84d66388a168446": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "UniProtKB:Q9NPG1"
        },
        "154db2f4ddd5015eba0a03538472d32e084cbb60491bec57fbe7277aca0ded9c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0042813",
          "object": "NCBIGene:8321"
        },
        "1a8cf8b066615a8d73798573205660607cd78c70878db53f5d64260f52c94669": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0005634"
        },
        "67bece9f0d395cca6815d90323c3fe39c8c9aa7b89dc0634715c25f4467c259d": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0005634"
        },
        "4f80cf21ed37ffaac7c2772e366dabaa5225a6da5cd3cf6317148fd25db44be2": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0045294",
          "object": "UBERON:0001062"
        },
        "1d3cb1e48d3482957d8d3e68e55d517acc43ec705625ad5488b19d1f5c526da3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001077",
          "object": "GO:0005654"
        },
        "2b9d70ffa248d93a7a0024e079e8f5fa10822ed9a8d1dcd2d8b2fe9df4bc1798": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019210",
          "object": "GO:0005794"
        },
        "8dfda3e75b1243f47a3f9d85b435e28b608a0b00ddf273d694fd064f38cb7fbf": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004197",
          "object": "GO:0005622"
        },
        "52d20f2f8158bf670961803c6c36e654a387a0f937df499ccd3290526cda999d": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0010997",
          "object": "UniProtKB:P60484"
        },
        "f40e1d6971bbcc7fd077a600720182d3c9e81c0d78017709d3807c3f505d6312": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "UniProtKB:O60907"
        },
        "1c49d8e164b251d97dc72edea09a9a300e9020e1ee00723c42697ee2c1d754ec": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0070412",
          "object": "GO:0016323"
        },
        "15c26430da599fafcc6f4d6cf3de1abf7caa18450074269dc2ace333ba5ffcda": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019899",
          "object": "GO:0005886"
        },
        "99b38bc747c58520c285fcc4ebd3c245c2554c86c9283e592c58e6faebad4caa": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:4609"
        },
        "ad7acf0f4a49c1df1f4a554e8c42178d9198d16f96eadf3cef15c938dc23dfbc": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0008013",
          "object": "UniProtKB:Q92997"
        },
        "4cd65f8f37878af08294f305260f1cc5f16db78023265c692bf60b8bd3e51392": {
          "predicate": "biolink:part_of",
          "subject": "GO:0019900",
          "object": "GO:0060070"
        },
        "205bee2ac06f7d3811d85011fc9af719b9583100cbfa0db8311ba8f489ea766b": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005794"
        },
        "dc075fddc6799eb277136ad19a07b363c5ad5359afaef922884d8208daeda28c": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0005925"
        },
        "ccc2a0a8305fd21310e749c4f149f74e81b3a801d2c1492a21b826d5a05808e0": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0017147",
          "object": "UniProtKB:Q9NPG1"
        },
        "f0f08667f909e2ac3b88a3dfb671ef8269698ca9e86bf24223a60d94f7a6f0c7": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019903",
          "object": "GO:0016323"
        },
        "ca07c85ff547eb67c837138d578793fd7489091a4243112bc4ac716d30f78f63": {
          "predicate": "biolink:part_of",
          "subject": "GO:0070742",
          "object": "ENVO:02500000"
        },
        "b4b137bff9a2ab94238df27fea9c7d93ee87ae721fc4bc818598a577295ff1ff": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "NCBIGene:79718"
        },
        "9e26bce5a6fd2505829093e252cbc208448779932e14f542cf2c97b7f8ad4b02": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019900",
          "object": "GO:0016328"
        },
        "f3439fa7e7ea0479e3104fdbd231de7008466ce45d5fa9fdd57383360316cbe3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0005578"
        },
        "52dc7e06472e3d7227b79d795a9f640e37c68f7a7fb3f8e2fa0f69d6e61402c0": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019899",
          "object": "GO:0005634"
        },
        "0f631f442a8e38c4441f0c2e4dbba4ddf0460e96772fe2b86df2699ea669497c": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030165",
          "object": "UBERON:0001062"
        },
        "0bbe60bd7a28a1eddb98c796141f7d7259bbb4fef71b84d74ac340cdde0f2ec0": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0070411",
          "object": "UBERON:0001062"
        },
        "b17692f7481d02c0f6502a2a7b9e3606c8e12e0f3ac507cf5a6626525c80bddb": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0030331",
          "object": "UBERON:0001062"
        },
        "636158c987577cecbe30a534ec5b1bf61fc5540112c404fe4ae1d2fd90ea0378": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0004725",
          "object": "GO:0005654"
        },
        "1bf0bb175ad244102a186b3d8fe7b0e9bc3f330cd3bf00aad2a9737a623d9481": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0043005"
        },
        "6b78667586b98f06d8ab3794b6c5f20715788da85b4a9b8620e2f483b912f288": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0042802",
          "object": "GO:0042995"
        },
        "f8bcfe95d0829b89fc49e238162016804d228fa768ba56dccd825c0056eb7fb6": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0046982",
          "object": "NCBIGene:8322"
        },
        "50a42ed2288cc2279100cb564cc191027f9ce67d23b2cf35d0c98bc7976cad23": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001078",
          "object": "GO:0005634"
        },
        "4931f75e96d300a2e6d8352840837b8ad6d52fbb73a1d7d716d8c5d00600b67f": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0003677",
          "object": "UniProtKB:Q9HCK8"
        },
        "08a88805123c68a7d00a370365faca2ee9abcf70a5a8af43b1da4941bec6d1d2": {
          "predicate": "biolink:part_of",
          "subject": "GO:0000978",
          "object": "ENVO:02500000"
        },
        "3da6729ba3403d8b55ae07dc304bbce4b35fc840e83b8cb337816304ab97e928": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0019534",
          "object": "GO:0005886"
        },
        "ac710338934ac9b923acccbf51457424026cae03d3e1e6340bf5f2a40c022d66": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0001077",
          "object": "UniProtKB:P01106"
        },
        "419ff13f7d998e90062df19168394b82420a171c00a3b124e205d388849930e9": {
          "predicate": "biolink:occurs_in",
          "subject": "ENVO:02500000",
          "object": "GO:0005886"
        },
        "2bd6b81e55909c27a8ff7eafae75501c61e1164df335bd451caf55a328b1fdcd": {
          "predicate": "biolink:enabled_by",
          "subject": "GO:0019901",
          "object": "NCBIGene:1855"
        },
        "9ce23db57dacca5b5e06f09f8a2bf2d222fa2bfc6eada23184d84f3f312ffa22": {
          "predicate": "biolink:part_of",
          "subject": "GO:0030165",
          "object": "ENVO:02500000"
        },
        "73f4ae1df36d63887da107755c3cb2da0274f85069c1ccccc740a17b383bb328": {
          "predicate": "biolink:enabled_by",
          "subject": "ENVO:02500000",
          "object": "UBERON:0001062"
        },
        "69c23e05b597893ab4750d0b1531915f0155b0ccf16ee953fc9294d2b73bdb01": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0043027",
          "object": "GO:0005737"
        },
        "ef62411833063b7461a820810512634656556a1715a56cc7e83302bf3125b8df": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0044212",
          "object": "GO:0016328"
        },
        "7939368fd576ad4cd316a11215c7b84e37d66907673dd79acdbe409e6d74d5ff": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0005109",
          "object": "GO:0031410"
        },
        "b6300a4a9c1355737e2504c3b630c937b4ff7998b9ce593e880bcd99378935b9": {
          "predicate": "biolink:part_of",
          "subject": "GO:0034236",
          "object": "GO:0060070"
        },
        "c63c5c8a4f987451fe5bfc27498e511fc920a9da66df999b23cbafb02b0ca206": {
          "predicate": "biolink:part_of",
          "subject": "GO:0035326",
          "object": "GO:0060070"
        },
        "ee77d53a6386b38caf9e8bc6d83deee4392890f5503a527e95cebcf60f0837b8": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:1990188",
          "object": "GO:0005634"
        },
        "180e94efa4cfb043155b499fdb125957090482eacd6c652a0194b5cf347e37f3": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0001102",
          "object": "GO:0005886"
        },
        "c90aa41455b0870c8f53c38be76c34f285af216c1f108a450d5bf317e1b9cd19": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0008022",
          "object": "GO:0005719"
        },
        "a655fa576a0db4a7bcac171dcebefa75b23bac20efefb05ee674a99e67bc8b8f": {
          "predicate": "biolink:occurs_in",
          "subject": "GO:0030165",
          "object": "GO:0009898"
        }
      }
    },
    "results": [
      {
        "node_bindings": {
          "n0": [
            {
              "id": "UniProtKB:P35222"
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
              "id": "6e092c168b8a6527b4fe203e6c0212f00270dbadf64d5ef20bb3f9967739c155"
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
          "categories": ["biolink:BiologicalProcessOrActivity"]
        },
        "n1": {
          "categories": ["biolink:AnatomicalEntity"],
          "ids": ["GO:0005737"]
        }
      },
      "edges": {
        "e0": {
          "subject": "n0",
          "object": "n1",
          "predicates": ["biolink:occurs_in"]
        }
      }
    }
  }
}
```
**Curl command for the query above:**

```
curl -X POST "https://cam-kp-api.renci.org/1.3.0/query?limit=10" -H  "accept: application/json" -H  "Content-Type: application/json" -d "{\"message\":{\"query_graph\":{\"nodes\":{\"n0\":{\"categories\":[\"biolink:BiologicalProcessOrActivity\"]},\"n1\":{\"categories\":[\"biolink:AnatomicalEntity\"],\"ids\":[\"GO:0005737\"]}},\"edges\":{\"e0\":{\"subject\":\"n0\",\"object\":\"n1\",\"predicates\":[\"biolink:occurs_in\"]}}}}}"
```

### 3. Find genes causally upstream of the activity of ‘GPR35’, specifically occurring within leukocytes (CL:0000738).

```json
{
  "message": {
    "query_graph": {
      "nodes": {
        "n0": {
          "categories": ["biolink:GeneOrGeneProduct"]
        },
        "n1": {
          "categories": ["biolink:GeneOrGeneProduct"],
          "ids": ["UniProtKB:Q9HC97"]
        },
        "n2": {
          "categories": ["biolink:AnatomicalEntity"],
          "ids": ["CL:0000738"]
        }
      },
      "edges": {
        "e0": {
          "subject": "n0",
          "object": "n1",
          "predicates": ["biolink:affects_activity_of"]
        },
        "e1": {
          "subject": "n1",
          "object": "n2",
          "predicates": ["biolink:part_of"]
        }
      }
    }
  }
}
```
**Curl command for the query above:**

```
curl -X POST "https://cam-kp-api.renci.org/1.3.0/query?limit=10" -H  "accept: application/json" -H  "Content-Type: application/json" -d "{\"message\":{\"query_graph\":{\"nodes\":{\"n0\":{\"categories\":[\"biolink:GeneOrGeneProduct\"]},\"n1\":{\"categories\":[\"biolink:GeneOrGeneProduct\"],\"ids\":[\"UniProtKB:Q9HC97\"]},\"n2\":{\"categories\":[\"biolink:AnatomicalEntity\"],\"ids\":[\"CL:0000738\"]}},\"edges\":{\"e0\":{\"subject\":\"n0\",\"object\":\"n1\",\"predicates\":[\"biolink:affects_activity_of\"]},\"e1\":{\"subject\":\"n1\",\"object\":\"n2\",\"predicates\":[\"biolink:part_of\"]}}}}}"
```