# LoSA: A Local Structural Approach to Adversarial Attack on Knowledge Graph-based Question Answering Systems

This repository contains code to perform adversarial attacks on Knowledge Graph Question Answering (KGQA) systems using the **QALD-9 dataset**.  
The approach manipulates the knowledge graph structure to evaluate the robustness of KGQA models.

---

## 📂 Input Datasets

### 1. QALD-9 Question-Answer Dataset
- **URL:** [QALD-9 Question Answer](https://qald.sebastianwalter.org/)
- **Description:**  
  Contains natural language questions and their corresponding SPARQL queries over DBpedia.  
  Used for evaluating system performance **before** and **after** adversarial attacks.

---

### 2. DBpedia RDF Dump (2016-10)
- **URL:** [DBpedia Dump for QALD-9](http://downloads.dbpedia.org/2016-10/core/)
- **Description:**  
  The full DBpedia knowledge graph in **RDF N-Triples** format.  

---

### 3. Wikidata Dataset (2022)
- **URL:** [DBpedia Dump for QALD-9](https://files.dice-research.org/datasets/Wikidata/2022-02-14-all-BETA/)