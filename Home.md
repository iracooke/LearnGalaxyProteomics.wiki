#Introduction

This tutorial describes how to identify a list of proteins from tandem mass spectrometry data. Analyses of this type are a fundamental part of most proteomics studies and are sometimes refered to as "protein database search" or "protein sequencing". The data used in this tutorial are typical of many experiments, and represent a Mass Spec run from a single sample containing a complex mixture of proteins. 

The focus of this tutorial is running a complete analysis using free software that can be accessed via the [Galaxy](http://galaxyproject.org/) platform.  Most of the software is based on the [Trans Proteomic Pipeline](http://en.wikipedia.org/wiki/Trans-Proteomic_Pipeline) software suite, and was selected because it is widely used and provides good results if used properly. It is important to be aware that a huge array of other software exists for this task, including commercial offerings such as `Scaffold`, `Proteome Discoverer` and/or other open source projects such as [PeptideShaker](https://code.google.com/p/peptide-shaker/) and [OpenMS](https://github.com/OpenMS/OpenMS/wiki).  If you have access to commercial software, or the time to explore other open source software we would encourage you to do so.  For this particular analysis (tandem MS database search) our experience is that the results do not vary wildly between different analysis platforms.


#Experimental Background

When analyzing mass spectrometry data it is important to understand how the data was collected, including particulars of the sample prep, and the running of the mass spectrometer and its associated hplc system.  This is true to a much greater extent than with nucleotide sequencing data where the sequence reads largely speak for themselves.

The data used in this tutorial was prepared as follows;

**Sample Prep**

1. Sample containing a mixture of intact proteins
2. Denature
3. Deal with cysteines
4. Digest, usually with Trypsin
5. Peptide mixture run on Mass Spec

The most important features of sample prep to note are;
- Organism or organisms
- Likely post-translational modifications
- Any other modifications to proteins (eg Deamidation of Glyco-sites)


**What happens in the instrument**

[Pierre to Describe what happens on the instrument]

Most important instrument parameters to note are;
- Parent ion mass accuraccy (usually as ppm)
- Fragment ion mass accuracy (usually as Da)
- Fragmentation type(s)

#Data Formats and Pre-processing

The good news is that the Mass Spec community, including many instrument vendors have developed a standard file format for raw data [mzML](http://www.psidev.info/mzml_1_0_0%20).  The bad news is that many of the old formats are still in widespread use, and most instruments don't produce it natively.  The reference implementation of the mzML standard is a software suite called [ProteoWizard](http://proteowizard.sourceforge.net/). ProteoWizard includes a very handy tool called `msconvert` that is capable of converting raw data from most instruments into `mzML` or into one of many other formats.  In addition to format conversion, `msconvert` can also perform a wide variety of noise filtering and peak-picking functions to prepare data for analysis.  A typical pre-processing involves;

1. Conversion from instrument .raw to mzML
2. Peak picking on both MS1 and MS2 data using vendor-native peak picking routines (built in to msconvert)
3. Denoising of MS2 data either by thresholding or (in this case) by keeping only the largest peaks withing a moving window
4. Convert spectrum identifiers into a standardized format

######Exercise 1: Inspect and convert formats in Galaxy

Mascot Generic Format (`mgf`) as its name suggests, is the data file format preferred by the `Mascot` search engine.  It is a simple text based format, and is usually used only for `MS/MS` scans. This exercise asks you to import data to a Galaxy workflow and then use the msconvert tool to convert it from mzML to mgf format.

1. Create a new workflow in Galaxy
2. Obtain the tutorial data by selecting `Shared Data` and then `Data Libraries` from the Galaxy menu.  Then select the data library named `Tutorial`
3. Click the check box beside the dataset named `SampleA.mzML` and then click the `GO` button to import it to the current history
4. Click `Analyze Data` to return to the history view and then click the eye icon on the history item to view the `mzML` file at text.  The file is almost impossible to read by hand but if you look closely you can see that information about pre-processing steps performed by `msconvert` is embedded in the file.  This can be useful if you ever receive data of unknown providence.
5. Select the `msconvert3` tool from within the `Mass Spec Data Conversion` submenu at on the left column of Galaxy.  Then select `mzML` as the input type and `mgf` as the output type before clicking`Execute`.
6. Rename the resulting output to `SampleA.mgf`
7. Inspect the contents of the `mgf` file by clicking the eye icon


#Theoretical Background (Peptide Fragmentation)

[figure: peptide fragmentation, a,b,c x,y,z ions]


#Protein Databases

In a perfect experiment we would obtain fragment ions for all the `b,y` pairs of each peptide.  If peaks can be unambiguously identified for all these pairs then the sequence of a peptide can simply be read off from the fragmentation spectrum itself.  Unfortunately this is almost never the case using current instrumentation, and the only practical method to determine the sequences of peptides and proteins present in a sample is to compare spectra with a database of potential proteins.  This `database` is usually just a `FASTA` formatted file containing amino acid sequences for all known proteins from your study organism.  Constructing this database is a crucial first step in any proteomics analysis because only peptide sequences present in the database will appear in the results.  In order to detect a peptide, its exact sequence must be explicitly included in the database. With this in mind, one might consider using a very large database such as the full content of the NCBI non-redundant database, but this should be avoided if possible because as the size of the search space increases, sensitivity decreases. 


#####Exercise 2: Import a database of protein sequences

Return to the `Tutorial` data library mentioned in the previous exercise. This time, select the `.fasta` file and import it to your history.  Inspect the first few items in the database in Galaxy.  Take note of the format of the database identifiers.

#####Exercise 3: Run an X!Tandem Search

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

#How Search Engines Work

When choosing search engine parameters it can be helpful to understand the basic algorithms that most search engines share. The workflow of a typical search engine is shown in the figure below and features the following steps;

1. The next spectrum in the dataset is loaded for consideration
2. The spectrum parent mass and the parent mass tolerance is used to select a small set of matching peptides from the database.  This is a crucial step because the number of peptides that fall within the matching mass window will determine the effective size of the search space.  It depends on many factors including
	a. The size of the protein database
	b. Variable modifications allowed on peptides
	c. Parent ion mass tolerance
	d. Number of allowed missed enzymatic cleavages
	e. Specificity of the enzyme used for digestion
3. Each of the matching peptides is scored against the spectrum. The nature of this scoring is where search engines typically differ from each other.
4. The highest scoring `peptide spectrum match` (PSM) is recorded along with its score.
5. Some form of global analysis of (PSM) scores is performed in order to determine a threshold of significance

#####Exercise 4: Convert pepXML to tabular format

Although the `pepXML` format is useful as input to other tools it is not designed to be read/analyzed directly. Galaxy includes a tool to convert `pepXML` into tabular (tab separated) format, which is much easier to read.

1. Select the pepXML to tabular tool
2. Select the pepXML file produce in the previous step as input
3. Run

Examine the resulting output file.  It contains many columns, of which the most interesting are probably the raw search engine score and the name of the protein from which each peptide has been derived.  Use the built-in plotting features of Galaxy to create a histogram of raw scores. 

1. Click the visualisation icon under the tabular search engine results in your Galaxy history. 
2. Choose ...

#Converting raw scores to Probabilities with Peptide Prophet

Raw search engine scores give a rough idea of the relative reliability of different PSM's (Peptide Sequence Matches) but it is much more useful to convert these raw scores into probabilities.  A probability (of being correct) allows you to decide on an acceptable false positive rate and accept PSMs above that level.  One of the first tools to make this calculation was `Peptide Prophet` and it remains in widespread use today.  Peptide Prophet is a 






