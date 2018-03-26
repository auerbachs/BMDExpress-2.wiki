Command Line
--------------------------

The BMDExpress Command line gives access to the full workflow of the BMDExpress application without having to navigate through a GUI. The results produced from the command line version can then be easily imported back into the application if the need arises. The command line can be run in 4 different modes: analyze, delete, export, and query. 

Analyze

The analyze command lets you perform a full analysis going through the entire BMDExpress workflow in a single command. It takes a single JSON configuration file as input with the following command:
bmdexpress2-cmd analyze --config-file

--config-file

The configuration file has four main configuration sections which are expressionDataConfigs, preFilterConfigs, bmdsConfigs, and categoryAnalysisConfigs.

The expressionDataConfig section is used to detail the initial input file containing the expression data. It contains fields to describe the platform the data comes from as well as whether or not the data was log transformed or not. Each instance of this section will create a single expression data output in the final bm2 file. 

The next section is the preFilterConfigs section. This section is used to describe the different prefilters that should be used on the initial expression data before running the BMD Analysis. There is a choice between three different prefilters which are anova, williams, and oriogen.  Each instance of this section will create a single prefilter output corresponding to the type of prefilter chosen. 

The next section is the bmdsConfigs which outlines the details for the BMDAnalysis. This section has three different sub sections which are the modelConfigs, bmdsBestModelSelection, and bmdsInputConfigs. Many instances of the modelConfigs can be used to evaluate a variety of models. However, only one instance of the other two sub sections is necessary. Each instance of the overall bmdsConfig section will generate a Benchmark Dose Analysis output in the bm2 file.

The last section is the categoryAnalysisConfigs which is used to define any category analyses you would like to compute on any previously generated BMDAnalysis file. There is a choice between three different category analysis types which are “defined”, “go”, and “pathway”. Each instance of this section will take a specified BMDAnalysis file and generate a single Functional Classification output in the bm2 file.

 The full list of fields for each section can be found below:

(* indicate required fields)
* expressionDataConfigs
  * inputFileName* - The file or directory with files to import
  * outputName - If not specified, the imported filename will be used
  * platform* - The name of the platform
  * logTransformation* - Choice between (NONE | BASE2 | BASE10 | NATURAL)
* preFilterConfigs
  * @type* - Choice between (“anova” | “williams” | “oriogen”)
  * inputName - If not specified, runs filter on all expression data sets
  * outputName - If not specified, assigns a default name
  * pValueCutoff* - Numeric value between 0 - 1
  * useMultipleTestingCorrection* - Choice between (true | false)
  * filterOutControlGenes* - Choice between (true | false)
  * useFoldChange* - Choice between (true | false)
  * foldChange* - Numeric value
  * numberOfPermutations* - Integer value [Only for Williams]
  * initialBootstraps* - Integer value [Only for Oriogen]
  * maxBootstraps* - Integer value [Only for Oriogen]
  * s0Adjustment* - Numeric value [Only for Oriogen]
* bmdsConfigs
  * modelConfigs*
    * @type* - Choice between (“poly” | “power” | “exp” | “hill”)
    * ExpModel* - Choice between (2 | 3 | 4 | 5) [Only for exponential]
    * Degree* - Choice between (1 | 2 | 3 | 4) [Only for poly]
  * bmdsBestModelSelection*
    * bestPolyTest* - Choice between (1 | 2)
    * pValueCutOff* - Numeric value
    * flagHillWithKParameter* - Choice between (true | false)
    * kParameterValue* - Choice between (1 | 2 | 3)
    * bestModelSelectionWithFlaggedHill* - Choice between (1 | 2 | 3 | 4 | 5)
    * modifyFlaggedHillWtihFractionMinBMD* - Numeric value
  * bmdsInputConfig*
    * maxIterations* - Integer value
    * confidenceLevel* - Numeric value
    * constantVariance - Choice between (true | false)
    * restrictPower - Choice between (true | false)
    * bmrFactor* - Numeric value
  * inputCategory* - Choice between (“anova” | “williams” | “oriogen” | “expression”)
  * inputName - If not specified, runs all “inputCategory” datasets
  * outputName - If not specified, outputs default name
  * killTime – number of seconds to allow models to run before destroying them. (default 600)
  * numberOfThreads* - Integer value
* categoryAnalysisConfigs
  * @type* - Choice between (“defined” | “go” | “pathway”)
  * inputName - If not specified, then all bmd analysis is run
  * outputName - If not specified, then default name is assigned
  * removePromiscuousProbes* - Choice between (true | false)
  * removeBMDGreaterHighDose* -
  * identifyConflictingProbeSets* -
  * correlationCutoffForConflictingProbeSets* -
  * bmdPValueCutoff - Numeric value
  * bmdBMDLRatioMin - Numeric value
  * bmduBMDRatioMin - Numeric value
  * nFoldBelowLowestDose - Numeric value
  * maxFoldChange - Numeric value
  * prefilterPValueMin - Numeric value
  * probeFilepath* - File path to probe to gene mapping [Only for defined]
  * categoryFilepath* - File path to the gene to category mapping [Only for defined]
  * goCategory* - Choice between (universal | biological_process | molecular_function | cellular components) [Only for GO]
  * signalingPathway* - REACTOME [Only for pathway]
* additional configs
  * bm2FileName - The file name of the bm2 file that will be outputted
  * jsonExportFileName - The file name of the json export file
  * overwrite - Choice between (true | false)

