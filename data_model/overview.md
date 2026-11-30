---
order: 1000
---

# Data Model Introduction

All HTAN Centers are required to encode their data and metadata in a **common HTAN Data Model**. The HTAN Data Model is created via a community Request for Comment (RFC) process, with participation from all HTAN Centers, and covers clinical, biospecimen, genomic, transcriptomic, proteomic, imaging and spatial profiling data.

> If you'd like to jump into the details, we have an archived github repo of the [HTAN Phase 1 Data Model](https://github.com/ncihtan/data-models) and also have an up-to-date specification of the [HTAN Phase 2 Data Model](https://htan2-data-model.readthedocs.io/en/main/index.html).

The HTAN Data Model encompasses **Metadata Standards**, **File Standards**, **Identifiers** and a **Relationship Model**. 

==- :icon-light-bulb: What do we mean by "Data Model"
- **Metadata Standards** are the attributes and valid values collected to describe participants (clinical metadata), specimens (biospecimen metadata) and assay files. 
- **File standards** include how files are organized (assay data levels), what file formats are accepted and specific requirements for the assay files themselves.
- **Identifiers** for participants, biospecimen and files indicate which HTAN Center contributed the data and provide a mechanism for relating different data files to each other. For this reason, HTAN has specific requirements for HTAN identifiers. 
- The **Relationship Model** describes how related data are connected to each other such as which specimens were used to produce data from a particular assay.

![HTAN Data Model Components](../img/What_is_a_data_model.svg)

===
HTAN has had two phases:
- HTAN Phase 2 (2025-present)
- HTAN Phase 1 (2018-2025)

==- :icon-alert: The Phase 1 and Phase 2 Data Models Differ.

Where possible, the **HTAN Phase 1 Data Model** leveraged previously defined data standards across the scientific research community, including the <a href="https://gdc.cancer.gov/" target="_blank" rel="noopener noreferrer">NCI Genomic Data Commons</a>, the <a href="https://www.humancellatlas.org/" target="_blank" rel="noopener noreferrer">Human Cell Atlas</a>, the <a href="https://hubmapconsortium.org/" target="_blank" rel="noopener noreferrer">Human Biomolecular Atlas Program (HuBMAP)</a> and the <a href="https://www.miti-consortium.org/" target="_blank" rel="noopener noreferrer">Minimum Information about Tissue Imaging (MITI)</a> reporting guidelines.

In **HTAN Phase 2**, the Data Model was updated with three main aims:
1. Align the HTAN Data Model with the NCI's Cancer Research Data Commons <a href="https://datacommons.cancer.gov/" target="_blank" rel="noopener noreferrer">(CRDC)</a> standards. 
2. Add or enhance existing standards to accommodate new assays. 
3. Refine and strengthen the model to support FAIR data sharing principles, by 
    - eliminating unused attributes;
    - changing requirements and valid values; 
    - clarifying attribute definitions; and
    - standardizing data file formats where possible. 

**For these reasons, Phase 1 and Phase 2 data may differ in terms of the file formats, metadata valid values or types of attributes collected.**
===
