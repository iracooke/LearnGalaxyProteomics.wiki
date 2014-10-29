

### Tutorial: Identifying Proteins from Tandem Mass Spec

This tutorial describes how to identify a list of proteins from tandem mass spectrometry data. Analyses of this type are a fundamental part of most proteomics studies and are sometimes refered to as "protein database search" or "protein sequencing". The data used in this tutorial are typical of many experiments, and represent a Mass Spec run from a single sample containing a complex mixture of proteins. 

The focus of this tutorial is running a complete analysis using free software that can be accessed via the [Galaxy](http://galaxyproject.org/) platform.  Most of the software is based on the [Trans Proteomic Pipeline](http://en.wikipedia.org/wiki/Trans-Proteomic_Pipeline) software suite, and was selected because it is widely used and provides good results if used properly. It is important to be aware that a huge array of other software exists for this task, including commercial offerings such as `Scaffold`, `Proteome Discoverer` and/or other open source projects such as [PeptideShaker](https://code.google.com/p/peptide-shaker/) and [OpenMS](https://github.com/OpenMS/OpenMS/wiki).  If you have access to commercial software, or the time to explore other open source software we would encourage you to do so.  For this particular analysis (tandem MS database search) our experience is that the results do not vary wildly between different analysis platforms.



######Exercise 1: Inspect and convert formats in Galaxy

Mascot Generic Format (`mgf`) as its name suggests, is the data file format preferred by the `Mascot` search engine.  It is a simple text based format, and is usually used only for `MS/MS` scans. This exercise asks you to import data to a Galaxy workflow and then use the msconvert tool to convert it from mzML to mgf format.

1. Create a new workflow in Galaxy
2. Obtain the tutorial data by selecting `Shared Data` and then `Data Libraries` from the Galaxy menu.  Then select the data library named `Tutorial`
3. Click the check box beside the dataset named `SampleA.mzML` and then click the `GO` button to import it to the current history
4. Click `Analyze Data` to return to the history view and then click the eye icon on the history item to view the `mzML` file at text.  The file is almost impossible to read by hand but if you look closely you can see that information about pre-processing steps performed by `msconvert` is embedded in the file.  This can be useful if you ever receive data of unknown providence.
5. Select the `msconvert3` tool from within the `Mass Spec Data Conversion` submenu at on the left column of Galaxy.  Then select `mzML` as the input type and `mgf` as the output type before clicking`Execute`.
6. Rename the resulting output to `SampleA.mgf`
7. Inspect the contents of the `mgf` file by clicking the eye icon

######Exercise 2: Import a database of protein sequences

Return to the `Tutorial` data library mentioned in the previous exercise. This time, select the `.fasta` file and import it to your history.  Inspect the first few items in the database in Galaxy.  Take note of the format of the database identifiers.

######Exercise 3: Run an X!Tandem Search

A large number of search engines now exist for proteomics data.  This exercise uses `X!Tandem` which is one of the fastest and most widely used. 

Initiate a search on the `SampleA` data entering the following parameters

1. Select `X!Tandem Search` from the `MS/MS Search` menu in the left pane of Galaxy
2. Select `SampleA.mgf` as the input file
3. Select the `.fasta` file as the database
4. Select `Carbamidomethyl C` as a fixed modification and `Oxidation of Methionine` as a variable modification
5. Select `Trypsin` for the enzyme
6. Allow up to 2 missed enzymatic cleavages
7. Adjust the parent mass tolerance to 10ppm
8. Adjust the fragment ion mass tolerance to 0.5 Da
9. Enter `4` for the number of CPUs
10. Click Run

The search should run for about 5-10 minutes and will produce an output file in `X!Tandem` xml format. A much more useful format is `pepXML` so the next step in the analysis will be to run a tool to convert from tandem to pepXML.

1. Select the tandem2pepXML tool from the left menu of Galaxy
2. Select the output from the previous step as input
3. Run


######Exercise 4: Convert pepXML to tabular format

Although the `pepXML` format is useful as input to other tools it is not designed to be read/analyzed directly. Galaxy includes a tool to convert `pepXML` into tabular (tab separated) format, which is much easier to read.

1. Select the pepXML to tabular tool
2. Select the pepXML file produce in the previous step as input
3. Run

Examine the resulting output file.  It contains many columns, of which the most interesting are probably the raw search engine score and the name of the protein from which each peptide has been derived.  Use the built-in plotting features of Galaxy to create a histogram of raw scores. 

1. Click the visualisation icon under the tabular search engine results in your Galaxy history. 
2. Choose ...
