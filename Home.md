Introduction
============

BMDExpress 2 is a desktop application that enables analysis of dose-response data produced in differential gene expression experiments. It provides a stepwise workflow that combines benchmark dose (BMD) calculation with functional classification analyses based on Gene Ontology ([GO](http://www.geneontology.org/)), Signaling Pathways ([Reactome](http://reactome.org/)), or custom categories provided by the user. The end results are estimates of doses at which various cellular processes are altered, based on an increase or decrease in response in expression levels compared to untreated controls. All the models contained in BMDExpress are versions of the models used in the [USEPA BMDS software](https://www.epa.gov/bmds). All models provided by the USEPA were incorporated into the software unmodified. For a detailed description of the models the user is referred to the [BMDS User Manual](https://www.epa.gov/bmds/benchmark-dose-software-bmds-user-manual).

An example BMDExpress 2.0 expression data file can be found [here](https://github.com/auerbachs/BMDExpress-2.0/blob/master/Example%20Data%20File_Affymetrix%20Rat%20230%202.0.txt).

An example BMDExpress 2.0 project file (.bm2) can be found [here](https://github.com/auerbachs/BMDExpress-2.0/blob/master/Example%20BMDExpress2%20Project.bm2). 

Basic Workflow
--------------

![](https://github.com/auerbachs/BMDExpress-2.0/blob/master/media/workflow.png)

A video tutorial that covers the entire workflow [can be found at this link](https://www.youtube.com/watch?v=8v2MCR5FTs4&list=PLX2Rd5DjtiTezKzk9Inf5nn5GWZ8TRBzd&index=1).

[Gene expression data is first imported into BMDExpress 2.](How-to-Use-the-Application#import-dose-response-data) The data must be correctly formatted. Excel files are not currently supported, but tab-delimited `.txt`, `.csv`, and `.dat` files are supported. Data sets can be prefiltered outside of BMDExpress (i.e., features can be removed through statistical filtering) and a subset of the data can be loaded and modeled. Alternatively the data set can be loaded in its entirety and filtered within BMDExpress (see below).

[Gene expression dose-response data is then (optionally) processed](One-way-ANOVA) using one-way analysis of variance (ANOVA) and a fold change filter to identify probes/probe sets that demonstrate dose-response behavior in accordance with user-specified thresholds. Filtering the probe sets for such a threshold in dose-response behavior is not required, but will reduce noise in the data and the computation time required in the subsequent steps in the analysis.

[Dose response data is then fit to one or more parameterized models](Benchmark-Dose-Analysis) [1]:

-   Power
-   Linear
-   Polynomial 2-4
-   Hill
-   Exponential 2-5

The model that best describes the data without having too much complexity is selected for subsequent procedures. [The user can apply two approaches for model selection](Benchmark-Dose-Analysis#benchmark-dose-data-options) including 1) a nested likelihood ratio test for the linear and polynomial models followed by an Akaike information criterion (AIC) that compares the best nested model to the exponential model, Hill model and the power model; or 2) a completely AIC-based selection process to compare all models. 

Once the best model is identified, [probe/probeset identifiers are mapped onto unique genes](Functional-Classifications) based on [NCBI Entrez Gene identifiers](https://www.ncbi.nlm.nih.gov/gene). Entrez Gene IDs are subsequently matched to corresponding [Gene Ontology](http://www.geneontology.org/), Signaling Pathway (e.g., [Reactome](http://www.reactome.org/)), or user defined categories. Summary values representing the central tendencies and associated variability of the BMD, benchmark dose lower confidence limits (BMDL) and benchmark dose upper confidence limits (BMDU) for all the genes in each category are then computed.

Unlike previous releases of BMDExpress, BMDExpress 2 is configured to permit batchwise computation of multiple data sets at every step of the workflow. This is accomplished by standard multi-select keyboard/mouse click combinations, depending on the host operating system.

[Results can then be exported](Overview-of-the-Main-View#exporting-analyses) for further analysis in other software packages.

Project files from BMDExpress 2 are saved in `.bm2` format. However, .bmd project files from the original BMDExpress can be imported in to the software and transformed into the `.bm2` format. 

Tutorial Videos
---------------

A playlist of video tutorials created by Scott Auerbach for BMDExpress 2 can be found [at this link on YouTube](https://www.youtube.com/playlist?list=PLX2Rd5DjtiTezKzk9Inf5nn5GWZ8TRBzd). Videos will also be linked in each section for their relevant functions.