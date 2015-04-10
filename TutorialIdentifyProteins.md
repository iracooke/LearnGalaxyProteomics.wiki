# Identifying Proteins from Tandem Mass Spec

This tutorial describes how to identify a list of proteins from tandem mass spectrometry data. Analyses of this type are a fundamental part of most proteomics studies since little can be done without at least identifying the proteins present.  This analysis is sometimes refered to as "protein database search" or even "protein sequencing", although (as shown below) amino acid sequences are not obtained _de novo_ with this method.

The data used in this tutorial were obtained from a single run on an Orbitrap Elite mass spectrometer.  The sample itself corresponds to a purified organelle from Mouse cells.  The aim of the tutorial will be to create a list of all proteins that can be confidently said to be present in the sample, and then to use this list to guess the identity of the "mystery" organelle.



### Step 1: Access mass spec data

1. [[Create a new history|BGGalaxy#create-a-new-history]] in Galaxy and name it `Organelle Tutorial`
2. Obtain the tutorial data by [[importing it from a shared dataset|BGGalaxy#import-tutorial-data]].  The datasets to import are `OrganelleOrbiBPIFilter.mzML` and `UniprotMouseD_20140716.fasta`.

After importing data the Organelle Sample data should appear in your history as an `mzML` file. Click the eye icon on the history item to view the `mzML` file as text.  The file is almost impossible to read by hand but if you look closely you can see that information about pre-processing steps performed by `msconvert` is embedded in the file.  This can be useful if you ever receive data of unknown providence.

Now try searching for the text `MS1 spectrum` in the page using your web browser's search function.  Looking closely you should see that this text appears once for every `MS1` spectrum in the file.  The file is large though and the browser can only see the first megabyte of it. 

###### Exercise 1

>How many `MS` scans are there in this dataset?

To answer this question you will need to use the `Select` tool from the `Filter and Sort` submenu to select lines matching the text `MS1 spectrum` in the whole file.  Then use the `Line/Word/Character` tool from the `Text Manipulation submenu` to count the number of lines returned by running the `Select` tool.


### Step 2: Convert formats

Before doing this step you may want to read some background on [[Mass Spec data formats|BGMSDataFormats]]

Mascot Generic Format (`mgf`) is the data file format preferred by the `Mascot` search engine.  It is a text based format, and is usually used _only for `MS/MS` scans_. This step asks you to use the `msconvert` tool to convert it from `mzML` to `mgf` format.

1. Select the `msconvert3` tool from within the `Mass Spec Data Conversion` submenu.  Then select `mzML` as the input type and `mgf` as the output type before clicking`Execute`.
2. [[Rename|BGGalaxy#rename-a-history-item]] the resulting output to `OrganelleSample.mgf`
3. Inspect the contents of the `mgf` file by clicking the eye icon

Note that the `mgf` file is much easier to read by hand than the `mzML` file.  Each `MS/MS` spectrum appears between `BEGIN IONS` and `END IONS` statements and simply consists of (`mz`,`intensity`) pairs.  Additional summary information about the precursor (whole peptide) ion such as its mass, retention time and charge are included. 

###### Exercise 2

This exercise and several future ones use the technique of selecting and counting lines that match a pattern.  Galaxy workflows are a way to make repetitive tasks like this much easier.  You may wish to [[follow these instructions|BGCreateFindCountItemsWorkflow]] to create a tiny workflow called `Find and Count Items` to make subsequent exercises easier.

>How many `MS/MS` scans are there in this dataset?

Use the same technique you used for the previous exercise (or your workflow). Remember that for every `MS/MS` scan there is one `BEGIN IONS` statement in the `mgf` file.


### Step 3: Obtain a Search Database

Setting up a search database is a critical step.  For this tutorial we have created a database for you, but it's still worth reading some [[background on the topic|BGProteinDatabases]].

Return to the `Tutorial` data library mentioned in the previous exercise. This time import the file named `UniprotMouseD_20140716.fasta` to your history.  Inspect the first few items in the database in Galaxy.  Take note of the format of the database identifiers. They are in Uniprot format and look like this;

>sp|Q9CQV8|1433B_MOUSE

The database also includes decoy sequences, appended at the end.  They have identifiers like this;

>decoy_rp75404


###### Exercise 3

>What is the ratio of decoys to non-decoys in the database?


### Step 4: Run a search

A large number of search engines now exist for proteomics data.  This exercise uses `X!Tandem` which is one of the fastest and most widely used. 

Initiate a search on the `Organelle` data as follows. 

1. Select the MS/MS Search submenu from the tool list at the left of Galaxy. 
2. Select the `X!Tandem Search` tool.
3. Enter parameters as shown in the table below (leave all others at their defaults)
4. Click Execute

Parameter Name | Value
-------------- | -----
Uploaded Fasta File | `UniprotMouseD_20140716.fasta`
MSMS File | `OrganelleSample.mgf`
Variable Modifications | `Oxidation M`
Fixed Modifications | `Carbamidomethyl C`
Missed Cleavages Allowed | `2`
Threads | `4`
Enzyme | `Trypsin`
Fragment Ion Tolerance | `0.5`
Precursor Ion Tolerance | `10 ppm`

The search should run for about 5-10 minutes and will produce an output file in `X!Tandem` xml format. A much more useful format is `pepXML` so the next step in the analysis will be to run a tool to convert from tandem to pepXML.

1. Select the `Tandem to pepXML` tool from the `MS/MS Search` submenu
2. Select the output from the previous step as input and click `Execute`

While the search is running, read some background theory on [[how search engine's work|BGSearchEngines]].

### Step 5: Convert Results to tabular format

Although the `pepXML` format is useful as input to other tools it is not designed to be read or analyzed directly. Galaxy includes a tool to convert `pepXML` into tabular (tab separated) format, which is much easier to read.  Tabular format also has the advantage that it can be downloaded and opened using many other programs including `Excel` and [R](http://cran.r-project.org/).

1. Select the `pepXML to Table` tool from the `Trans Proteomic Pipeline` submenu
2. Select the pepXML file produced in the previous step as input and click `Execute`

To get the most out of tabular files it is often necessary to know the column number corresponding to columns of interest.  Explore the column assignments in your tabular file by clicking on its title in your galaxy history.  This will show extra details about the item, including a handy preview where column numbers are displayed.

###### Exercise 4

>In what column number is the `assumed_charge` of peptides in the `pepXML` tabular file.

### Step 6: Sort tabular outputs

Examine the resulting output file.  It contains many columns, of which the most interesting are probably the raw search engine score and the name of the protein from which each peptide has been derived. Note the presence of plenty of decoy proteins among the results.  These decoys should tend to have quite poor scores compared with real hits.  The `raw_score` for `X!Tandem` searches is an `E-value`.  To push these decoys to the bottom of the list we can sort the data by `raw_score`. 

1. Select the `Sort` data tool from the `Filter and Sort` menu in the left pane of Galaxy
2. Choose to sort on `raw_score`.  This is column `c10` 
3. Select `Ascending order` for the sort direction (small E-values are good) and click `Execute`

Browse the resulting dataset.  The top of the file should now have very few decoys.


### Step 7: Convert raw scores to probabilities

Raw `X!Tandem` scores only give a rough estimate of the probability that a peptide to spectrum match (PSM) is correct. A better estimate can be obtained by running a tool that uses global statistical properties of the search to assign a probability to each PSM of being correct or incorrect.  A number of tools exist for this, and in this tutorial we use `Peptide Prophet`, which can work with a wide variety of different search engine scoring systems. It is extremely useful as it effectively converts disparate scores to the common scale of probability. The probabilities produced by `Peptide Prophet` can be used to set a threshold for acceptance.  For example we could decide to accept only PSM's with a probability greater than 0.95. Note that this is not the same as the False Discovery Rate which is computed by taking (1-p) for all the accepted PSM's and dividing by the total number of accepted PSM's. A widely used alternative to `Peptide Prophet` is [Percolator](http://per-colator.com/).

If you're curious about how `Peptide Prophet` works, take a look at [this explainer](http://proteome-software.wikispaces.com/file/view/peptide_prophet_dissected.pdf), or [the original paper](http://www.proteomecenter.org/classpubs/2keller.pdf)

1. Select the `Peptide Prophet` tool from the `Trans Proteomic Pipeline` submenu
2. Select the `X!Tandem` output in `pepXML` format generated earlier as input
3. Check the box that says `Use decoys to pin down the negative distribution`.  This is optional for `X!Tandem` and `Mascot` but essential for `OMSSA` and `MS-GF+`.
4. Enter `4` into the `Threads` parameter box. Click `Execute`
5. Convert the resulting `pepXML` file to tabular using the `PepXML to Table` tool

Take a look at the resulting tabular file.  Note that this time the `peptideprophet_prob` column is populated and contains numbers between 0 and 1.

###### Exercise 5

> How many PSM's have a peptideprophet probability greater than 0.95 ?
> How many decoys have a peptideprophet probability greater than 0.95 ?


To answer the first question you will need to the `Filter` tool from the `Filter and Sort` submenu. Also remember that Peptide Prophet probability is given in a column called `peptideprophet_prob`.  The syntax for "greater than or equal to" in the `Filter` tool is `>=`.

To answer the second question you will need to use the `Select` tool from the `Filter and Sort` submenu.


### Step 8: Perform Protein Inference

Up to this point we have looked at peptide to spectrum matches `PSMs`.  Each of the peptides observed will have come from a protein sequence in the `fasta` file that we used as a database, and this protein is recorded along with the `PSM` itself in all of the result tables we've viewed so far.  Unfortunately, the process of inferring the existence of proteins based on these `PSM`s is much more complicated than that because some peptides are found in more than one protein, and of course some proteins are supported by more than one `PSM`.

The `Protein Prophet` tool can be used to run a proper protein inference analysis, and assigns probabilities to individual proteins, as well as groups of related proteins.

1. Select the `Protein Prophet` tool from Galaxy
2. Choose the `pepXML` formatted output from `Peptide Prophet` as input and click `Execute`
3. Convert the resulting `protXML` to tabular using the `protXML to Table` tool.

###### Exercise 6

> How many proteins protein prophet probability greater than 0.95 ?

###### Exercise 7

Read over [[these notes|BGProteinProphet]] on Protein Prophet output.  Explore your output to find examples of different kinds of Protein groupings.

### Step 9: Functional enrichment analysis

This step will allow you to discover the identity of the Organelle that was used to create the sample.  We use the DAVID functional enrichment tool (a web based tool) to discover protein functional groups that are over-represented in the sample compared with a background of the entire Mouse proteome.

###### Exercise 8

1. First filter the tabular protein prophet results to protein prophet probability greater than or equal to 0.95
2. Use the Cut columns tool from the Text Manipulation menu to extract the fourth column from the filtered protein table (contains `protein_id`). 
3. Download this file to your desktop and rename it to `organelle.txt`
4. Open the [David Functional enrichment analysis tool](http://david.abcc.ncifcrf.gov/summary.jsp). 
5. Select `Upload` and choose the `organelle.txt file
6. Choose `Uniprot_ID` as the identifier type
7. Choose `Gene List` as the list type
8. Submit
9. Once the results are back, click the button that says "Functional Annotation Clustering"

> What organelle was contained in the sample?