# Identifying Proteins from Tandem Mass Spec

This tutorial describes how to identify a list of proteins from tandem mass spectrometry data. Analyses of this type are a fundamental part of most proteomics studies since little can be done without at least identifying the proteins present.  This analysis sometimes refered to as "protein database search" or even "protein sequencing", although (as shown below) amino acid sequences are not obtained _de novo_ with this method.

The data used in this tutorial were obtained from a single run on an Orbitrap Elite mass spectrometer.  The sample itself corresponds to a purified organelle from Mouse cells.  The aim of the tutorial will be to create a list of all proteins that can be confidently said to be present in the sample, and then to use this list to guess the identity of the "mystery" organelle.


### Step 1: Sample preparation

Start by [[reading this background topic|BGSamplePrep]] about how samples are prepared for mass spec.  This tutorial uses the [[Organelle sample data|SampleData#Organelle]].

### Step 2: Access mass spec data

1. Create a new history in Galaxy and name it `Organelle Tutorial`
2. Obtain the tutorial data by [[importing it from a shared dataset|BGGalaxy#import-tutorial-data]].  The datasets to import are `OrganelleOrbiBPIFilter.mzML` and `UniprotMouseD_20140716.fasta`.


### Step 3: Inspect and convert formats in Galaxy

Before doing this exercise you may want to read some background on [[Mass Spec data formats|BGMSDataFormats]]

Mascot Generic Format (`mgf`) is the data file format preferred by the `Mascot` search engine.  It is a text based format, and is usually used only for `MS/MS` scans. This exercise asks you to use the `msconvert` tool to convert it from `mzML` to `mgf` format.

After importing data (Step 2 above) the Organelle Sample data should appear in your history as an `mzML` file. Click the eye icon on the history item to view the `mzML` file as text.  The file is almost impossible to read by hand but if you look closely you can see that information about pre-processing steps performed by `msconvert` is embedded in the file.  This can be useful if you ever receive data of unknown providence.

1. Select the `msconvert3` tool from within the `Mass Spec Data Conversion` submenu.  Then select `mzML` as the input type and `mgf` as the output type before clicking`Execute`.
2. Rename the resulting output to `OrganelleSample.mgf`
3. Inspect the contents of the `mgf` file by clicking the eye icon

Note that the `mgf` file is much easier to read by hand.  Each `MS/MS` spectrum appears between `BEGIN IONS` and `END IONS` statements and simply consists of (`mz`,`intensity`) pairs.  Additional summary information about the precursor (whole peptide) ion such as its mass, retention time and charge are included.  Each spectrum is also given a unique `TITLE` which can is sometimes important because certain tools will parse the title to extract scan number, original filename and/or charge.  Tools from the `Trans Proteomic Pipeline` tool suite do this, and we have created the sample data with `TITLE` values that match its expectations.

###### Exercise

>How many `MS/MS` scans are there in this dataset?

To answer this question you will need to use the `Select` tool from the `Filter and Sort` submenu to select lines matching an expression.  Then use the `Line/Word/Character` count tool from the `Text Manipulation submenu`.  Remember that for every `MS/MS` scan there is one `BEGIN IONS` and one `END IONS` statement in the `mgf` file.

>How many `MS` scans are there in the dataset?

Use the same principle as the previous exercise but search for the text `MS1 spectrum` within the `mzML` file.

### Step 4: Obtain a Search Database

Setting up a search database is a critical step.  For this tutorial we have created a database for you, but it's still worth reading some [[background on the topic|BGProteinDatabases]].

Return to the `Tutorial` data library mentioned in the previous exercise. This time import the file named `UniprotMouseD_20140716.fasta` to your history.  Inspect the first few items in the database in Galaxy.  Take note of the format of the database identifiers. They are in Uniprot format and look like this;

>sp|Q9CQV8|1433B_MOUSE

The database also includes an equal number of decoy sequences, appended at the end.  They have identifiers like this;

>decoy_rp75404


###### Exercise

>How many non-decoy sequences are there in this database?


### Step 5: Run a search

A large number of search engines now exist for proteomics data.  This exercise uses `X!Tandem` which is one of the fastest and most widely used. 

Initiate a search on the `Organelle` data as follows. 

1. Select the MS/MS Search menu from the tool list at the left of Galaxy. 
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

1. Select the `Tandem to pepXML` tool from the left menu of Galaxy
2. Select the output from the previous step as input and click `Execute`

While the search is running, read some background theory on [[how search engine's work|BGSearchEngines]].

### Step 6: Convert Results to tabular format

Although the `pepXML` format is useful as input to other tools it is not designed to be read or analyzed directly. Galaxy includes a tool to convert `pepXML` into tabular (tab separated) format, which is much easier to read.  Tabular format also has the advantage that it can be downloaded and opened using many other programs including `Excel` and [R](http://cran.r-project.org/).

1. Select the `pepXML to Table` tool from the `Trans Proteomic Pipeline` submenu
2. Select the pepXML file produced in the previous step as input and click `Execute`



### Step 7: Sort tabular outputs

Examine the resulting output file.  It contains many columns, of which the most interesting are probably the raw search engine score and the name of the protein from which each peptide has been derived. Note the presence of plenty of decoy proteins among the results.  These decoys should tend to have quite poor scores compared with real hits.  The `raw_score` for `X!Tandem` searches is an `E-value`.  To push these decoys to the bottom of the list we can sort the data by `raw_score`. 

1. Select the `Sort` data tool from the `Filter and Sort` menu in the left pane of Galaxy
2. Choose to sort on column `c10` 
3. Select `Ascending order` for the sort direction (small E-values are good) and click `Execute`

Browse the resulting dataset.  The top of the file should now have very few decoys.


### Step 8: Convert raw scores to probabilities

Raw `X!Tandem` scores only give a rough estimate of the probability that a peptide to spectrum match (PSM) is correct. A better estimate can be obtained by running a tool that uses global statistical properties of the search to assign a probability to each PSM of being correct or incorrect.  A number of tools exist for this, and in this tutorial we use `Peptide Prophet`, which can work with a wide variety of different search engine scoring systems. It is extremely useful as it effectively converts disparate scores to the common scale of probability. A probability (of being correct) allows you to decide on an acceptable false positive rate and accept PSMs above that level. A widely used alternative to `Peptide Prophet` is [Percolator](http://per-colator.com/).

If you're curious about how `Peptide Prophet` works, take a look at [this explainer](http://proteome-software.wikispaces.com/file/view/peptide_prophet_dissected.pdf), or [the original paper](http://www.proteomecenter.org/classpubs/2keller.pdf)

1. Select the `Peptide Prophet` tool from the left pane of Galaxy
2. Select the `X!Tandem` output in `pepXML` format generated earlier and click `Execute`
3. Check the box that says `Use decoys to pin down the negative distribution`.  This is optional for `X!Tandem` and `Mascot` but essential for `OMSSA` and `MS-GF+`.
4. Enter `4` into the `Threads` parameter box. Click `Execute`

Take a look at the resulting tabular file.  Note that this time the `peptideprophet_prob` column is populated and contains numbers between 0 and 1.

###### Exercise

> How many PSM's remain at 5% false discovery rate (FDR)? 
> What percentage of decoys are present at 5% FDR?

To answer both these questions you will need to use tools from the `Text Manipulation` and `Filter and Sort` submenu's.  Also remember that keeping PSM's at an FDR of `5%` corresponds to a `peptideprophet_prob` of `0.95` or greater.

### Step 9: Perform Protein Inference

Up to this point we have looked at peptide to spectrum matches `PSMs`.  Each of the peptides observed will have come from a protein sequence in the `fasta` file that we used as a database, and this protein is recorded along with the `PSM` itself in all of the result tables we've viewed so far.  Unfortunately, the process of inferring the existence of proteins based on these `PSM`s is much more complicated than that because some peptides are found in more than one protein, and of course some proteins are supported by more than one `PSM`.

The `Protein Prophet` tool can be used to run a proper protein inference analysis, and assigns probabilities to individual proteins, as well as groups of related proteins.

1. Select the `Protein Prophet` tool from Galaxy
2. Choose the `pepXML` formatted output from `Peptide Prophet` as input and click `Execute`
3. Convert the resulting `protXML` to tabular using the `protXML to Table` tool.

###### Exercise

> How many protein groups are present at 5% FDR

###### Exercise

1. First filter the tabular protein prophet results to 5% FDR
2. Use the Cut columns tool from the Text Manipulation menu to extract the fourth column from the filtered protein table (contains `protein_id`). 
3. Download this file to your desktop and rename it to `organelle.txt`
4. Open the [David Functional enrichment analysis tool](http://david.abcc.ncifcrf.gov/summary.jsp). 
5. Select `Upload` and choose the `organelle.txt file
6. Choose `Uniprot_ID` as the identifier type
7. Choose `Gene List` as the list type
8. Submit
9. Examine Functional clusters

> What organelle was contained in the sample?
