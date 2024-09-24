This GitHub wiki page is a living document. Changes and additions are expected as the project advances through different phases of the research life cycle. Suggestions of additions and/or clarifications are welcomed!

# Overview

Phenotype is our primary window to assess biodiversity. It comprises morphology, physiology, behaviour, and any observable traits of organisms. The last decades experienced a massive increase in the amount of phenotypic data produced, particularly morphological data, usually stored as anatomical descriptions, illustrations, and photographs. We now have phenotypic data on a scale never imagined before; a revolution often referred to as ‘Phenomics’ [[1](https://doi.org/10.1038/nrg2897)]. Unfortunately, much of the data produced are still stored in formats ‘opaque’ to computers; they are difficult to translate between researchers from different fields of science; thus, it cannot be easily integrated across domains of knowledge.

Ontologies—structured controlled vocabularies—are powerful tools for data modelling offering new perspectives to the study of phenotypes [[2](https://doi.org/10.1371/journal.pbio.1002033), [3](https://doi.org/10.1371/journal.pcbi.1008376), [4](https://doi.org/10.1371/journal.pone.0010500), [5](https://doi.org/10.1093/molbev/msv223)]. For example, ontologies and other semantic web technologies can solve the problem of data integration, particularly pervasive in morphological data sets, by allowing data to be represented using common knowledge representation languages such as RDF, RDFS, and OWL [[3](https://doi.org/10.1371/journal.pcbi.1008376), [6](https://doi.org/10.1186/s13326-019-0204-6)] (see Table 1 for definitions). Ontologies offer the framework for analysing large-scale data sets in evolutionary biology, allowing the integration of morphology, genetics, development, and ecology.

The PhenoBees project constitute an effort to build a proof-of-concept knowledgebase of phenotypic traits of bees. Its main goal is to demonstrate the power of semantic data and ontologies to address questions about the evolution of phenotypic traits of bees, particularly their morphology. Bees are remarkably diverse in their morphology, physiology, behaviour, and ecology [7]. There are over 20,000 valid species distributed worldwide and occupying diverse habitats [[8](https://www.discoverlife.org/mp/20q?guide=Apoidea_species), [9](https://doi.org/10.1016/j.cub.2020.10.053)]. Bees include the well-known model organism Apis mellifera Linnaeus, for which there is vast literature on genetics, development, physiology, and behaviour [7]. Bees are major pollinators in cultivated lands and natural habitats, well-known for their close interactions with flowering plants [[10](https://doi.org/10.1038/nature20588), [11](https://doi.org/10.1016/j.cub.2023.07.005)]. Furthermore, morphological functional traits of bees (e.g., body size, glossal length) have been used to assess available floral resources, changes in vegetation composition, and impacts of land usage in natural habitats, demonstrating they key role as models in ecology and conservation as well [e.g., [12](https://doi.org/10.1111/gcb.13921)]. Therefore, researchers from disparate domains of knowledge, from taxonomy to genetics, physiology, ecology, and conservation, would benefit if a common framework for representing bee anatomy were available.


# The PhenoBees workflow and knowledgebase

<p align="center">
  <img src="https://github.com/diegosasso/PhenoBees/blob/main/images/phenobees_logo.png" width="300" title="PhenoBees logo">
</p> 

The PhenoBees workflow and knowledgebase will be developed based on a few key principles:

1. Fairness. Phenotypic data annotations and semantic tools should be made FAIR compliant [[13](https://doi.org/10.1038/sdata.2016.18)].

2. Additivity. There is no need to “reinvent the wheel”. Phenotypic data annotations should reuse available ontologies as much as possible (e.g., see: [OBO Foundry](https://obofoundry.org/)). Similarly, whenever possible, semantic tools should incorporate and expand on available methods, technologies, and infrastructure.

3. Modularity. Phenotypic semantic data and semantic tools produced in this project should be able to be reused/redeployed in other studies and/or software applications.

4. Simplicity. New tools developed in this project should be intuitive and accessible to everyone. The semantic workflow and knowledgebase should be easy-to-access and easy-to-use to scientists with varied backgrounds in programming and diverse research interests (e.g., taxonomy, ecology, genetics).

5. Community. Everyone can contribute. This project aims to foster collaborations among researchers from different taxonomic groups (e.g., primarily bees, but experts on other groups are welcomed) and domains of knowledge to build a community around the application of semantic data in comparative biology. Anyone interested in contributing to phenotypic data annotation and/or development of semantic tools can help.


A summary of the main steps involved in the project development are presented below (see also the diagram below, steps S1-S4).

<p align="center">
  <img src="https://github.com/diegosasso/PhenoBees/blob/main/images/phenobees_diagram.png" width="1200" title="PhenoBees logo">
</p> 

### Step 1
Phylogenetic character statements will be translated to phenotypic semantic statements using the modelling computer language [PhenoScript](https://github.com/sergeitarasov/PhenoScript/wiki). Primary data sources will include published phylogenetic character matrices and comparative morphological descriptions. The initial morphological dataset will be enriched with potential genetic, ecological, and environmental data available; complementary phenotypic information (e.g., functional traits); and additional sources (e.g., photographs). A common semantic data model, metadata standards, and annotation protocol for phenotypic trait data will be discussed and developed. Guidelines and recommendations for publications producing new phenotypic semantic statements will be provided.

### Step 2
A workflow for processing the phenotypic semantic data will be developed based upon [Montanaro et al. (2023)](https://doi.org/10.3897/BDJ.12.e121562) and [Pheno-Repo](https://github.com/phenoscape/pheno-repo). The data processing will consist of validating the format of semantic phenotypic descriptions, merging individual files and ontologies, and checking for logical consistency. The core data produced in this project in addition to phenotypic semantic data eventually published and stored in open repositories (e.g., supplemental data files of published papers uploaded to Zenodo under the tag ‘PhenoBees’) will be processed periodically and automatically uploaded to this GitHub repository to build the PhenoBees knowledgebase. Thus, this GitHub repository will act as the hub to retrieve, merge, and store snapshots of the current knowledge on bee phenotypes represented as several published semantic phenotypic descriptions.

### Step 3
A workflow and tools for accessing the knowledgebase will be developed. Data will be made available as raw semantic data in XML/RDFS/OWL format and as tabular data in CSV format using new scripts developed in this project.

### Step 4
New tools for analyzing comparative semantic data will be developed. More details in the near future… 

If you are interested in learning more about this project, semantic data, and the comparative tools that will be developed in the near future, please contact: Diego S. Porto via diego.sassoporto@helsinki.fi.

