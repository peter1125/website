---
title: "The openVA toolkit for Verbal Autopsies"
date: 2023-02-24
publishDate: 
authors: ["Zehang Richard Li", "Jason Thomas", "Eungang Choi", "Tyler H. McCormick", "Samuel J. Clark"]
publication_types: ["2"]
abstract: "Verbal autopsy (VA) is a survey-based tool widely used to infer cause of death (COD) in regions without complete-coverage civil registration and vital statistics systems. In such settings, many deaths happen outside of medical facilities and are not officially documented by a medical professional. VA surveys, consisting of signs and symptoms reported by a person close to the decedent, are used to infer the cause of death for an individual, and to estimate and monitor the cause of death distribution in the population. Several classification algorithms have been developed and widely used to assign cause of death using VA data. However, The incompatibility between different idiosyncratic model implementations and required data structure makes it difficult to systematically apply and compare different methods. The openVA package provides the first standardized framework for analyzing VA data that is compatible with all openly available methods and data structure. It provides an open-sourced, R implementation of several most widely used VA methods. It supports different data input and output formats, and customizable information about the associations between causes and symptoms. The paper discusses the relevant algorithms, their implementations in R packages under the openVA suite, and demonstrates the pipeline of model fitting, summary, comparison, and visualization in the R environment."
summary: "Eungang Choi and co-authors explain how the openVA toolkit in R compares methods for estimating causes of death from verbal autopsy interviews."
featured: true
publication: "The R Journal"
links:
  - name: Journal
    url: "https://journal.r-project.org/articles/RJ-2023-020/"
url_pdf: "https://journal.r-project.org/articles/RJ-2023-020/openVA-RJ-R1.pdf"
doi: "10.32614/RJ-2023-020"
---

Eungang Choi co-authored the [openVA toolkit paper in The R Journal](https://journal.r-project.org/articles/RJ-2023-020/) and contributed to [pyCrossVA](https://github.com/verbal-autopsy-software/pyCrossVA). The Python package turns responses from verbal autopsy questionnaires into the data formats used by cause-of-death algorithms.
