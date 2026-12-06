# Ontology-Driven Hybrid Intelligence for Crime Series Detection and Explainable Investigative Lead Generation

**Authors:** Komali Devireddy (se26maid007@mahindrauniversity.edu.in), Jahnavi Battula (se26maid010@mahindrauniversity.edu.in)
Mahindra University, Hyderabad, India

This repository has the prototype and data behind the IEEE paper of the same title. One Python script loads crime records into an OWL/RDF ontology. It then finds repeating crime patterns, builds an incident similarity network, trains a Random Forest crime-type classifier and applies two linkage rules with a time window. Every result is written back into the ontology together with its explanation.

> **Important:** All data here is **synthetic**: it was generated for the demonstration and does not describe real police records. The outputs are **leads for human review**. They do not show identity, responsibility or guilt.

---

## Contents

| File | Description |
|---|---|
| `pipeline.py` | The full prototype: data generation, validation, ontology, knowledge graph, patterns, similarity, classifier, rules, figures |
| `incidents.csv` | 40 synthetic incidents (ID, date, crime type, location, time period, method, evidence type) |
| `involvements.csv` | 77 person–incident involvements (incident ID, person ID, role) |
| `crime_kg.ttl` | Final knowledge base exported in Turtle format (1,374 RDF triples) |
| `metrics.json` | Every number reported in the paper |
| `fig_pipeline.png` | Fig. 1: pipeline diagram |
| `fig_patterns.png` | Fig. 2: incidents per recurring pattern |
| `fig_similarity.png` | Fig. 3: incident similarity network (θ = 3) |
| `fig_cm.png` | Fig. 4: confusion matrix of the classifier |
| `IEEE_Crime_Ontology_Paper_Devireddy_Battula.pdf` / `.docx` | The paper (IEEE two-column format) |

---

## Requirements

- Python 3.10 or newer
- Packages: `pandas`, `numpy`, `networkx`, `scikit-learn`, `matplotlib`

```bash
pip install pandas numpy networkx scikit-learn matplotlib
```

The script needs no RDF library. It stores triples in a lightweight in-memory store and exports standard Turtle. To run SPARQL queries on the result, load `crime_kg.ttl` into any RDF tool, such as rdflib, Apache Jena or GraphDB (see below).

---

## How to Run

```bash
python pipeline.py
```

The script runs in a few seconds. It overwrites the CSV files, `crime_kg.ttl`, `metrics.json` and the four figures, and prints the metrics to the console. All random choices use fixed seeds (data seed 7, Random Forest seed 42, cross-validation seed 1), so the outputs match the paper exactly.

Outputs are written to the same folder as `pipeline.py`.

---

## Pipeline Stages

1. **Synthetic dataset:** 40 incidents. 29 of them come from six hidden crime series, and in each of those the time period has a 15% chance of being changed to mimic a recording error. The other 11 are noise incidents. Each incident has 1–3 people involved, each in a role (Victim, Witness, Person_of_Interest).
2. **Validation:** checks for invalid references, duplicate IDs and missing values. All checks pass.
3. **Ontology:** 15 OWL classes, 14 object properties and 20 data properties. Roles are attached to a per-incident `PersonInvolvement` node, not to the person.
4. **Knowledge graph:** a NetworkX graph with 66 nodes and 157 edges.
5. **Pattern discovery:** incidents that match on crime type, location, time period and method are grouped. This gives 6 recurring patterns covering 21 incidents.
6. **Similarity network:** each pair of incidents is compared on 5 attributes, at thresholds θ = 3 (85 links) and θ = 4 (45 links, all within a series).
7. **Classifier:** a Random Forest (200 trees) evaluated with leave-one-out and repeated stratified cross-validation, against a majority baseline and single-feature models.
8. **Linkage rules:**
   - **R1:** the same person appears in two incidents of the same pattern.
   - **R2:** the same person appears in two incidents that share at least 4 attributes but are not in the same pattern.
   - Each finding is placed in **Tier A** (incidents ≤ 30 days apart) or **Tier B** (more than 30 days apart). This gives 16 findings for 6 persons.

---

## Key Results

| Measure | Value |
|---|---|
| RDF triples (final) | 1,374 |
| Recurring patterns / incidents covered | 6 / 21 of 40 |
| Series members recovered by exact patterns | 21 of 29 (72.4%), no false groupings |
| Similarity links θ = 3 / θ = 4 | 85 (71.8% same-series) / 45 (100% same-series) |
| Classifier LOOCV accuracy | 70.0% (majority baseline 30.0%) |
| Location-only accuracy | 72.5% (see the paper's limitations) |
| Linkage findings (R1 / R2) | 16 (8 / 8) for 6 persons |
| Tier A / Tier B | 11 / 5 |

---

## Querying the Knowledge Base with SPARQL

Example using rdflib:

```python
from rdflib import Graph
g = Graph().parse("crime_kg.ttl", format="turtle")

q = """
PREFIX ck: <http://example.org/crime-kg#>
SELECT ?finding ?rule ?person ?gap ?tier WHERE {
  ?finding a ck:ReasoningFinding ;
           ck:ruleId ?rule ;
           ck:concernsPerson ?person ;
           ck:dayGap ?gap ;
           ck:reviewTier ?tier .
} ORDER BY ?person
"""
for row in g.query(q):
    print(row)
```

Other useful queries:
- Incidents in a pattern: `?i ck:hasPattern ck:PAT01 .`
- Similar incidents: `ck:I018 ck:similarTo ?other .`
- Predictions: `?p a ck:MLPrediction ; ck:predictionFor ?i ; ck:predictedType ?pred ; ck:actualType ?actual .`

---

## Limitations

- The data is small and synthetic, so no result applies to real police records.
- The classifier relies mostly on location, and there is no independent test set.
- All attributes count equally, and the 30-day window and thresholds were not tuned.
- The script needs structured fields. It does not extract facts from written report narratives.
- Every evidence item is marked `Pending`, so evidence strength is not used.

---

## Citation

```
K. Devireddy and J. Battula, "Ontology-Driven Hybrid Intelligence for Crime Series
Detection and Explainable Investigative Lead Generation," Mahindra University, 2026.
```
