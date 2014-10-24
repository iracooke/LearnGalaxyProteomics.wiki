#Introduction

This tutorial describes how to identify a list of proteins from tandem mass spectrometry data. Analyses of this type are a fundamental part of most proteomics studies and are sometimes refered to as "protein database search" or "protein sequencing". The data used in this tutorial are typical of many experiments, and represent a Mass Spec run from a single sample containing a complex mixture of proteins. 

The focus of this tutorial is running a complete analysis using free software that can be accessed via the [Galaxy](http://galaxyproject.org/) platform.  Most of the software is based on the [Trans Proteomic Pipeline](http://en.wikipedia.org/wiki/Trans-Proteomic_Pipeline) software suite, and was selected because it is widely used and provides good results if used properly. It is important to be aware that a huge array of other software exists for this task, including commercial offerings such as `Scaffold`, `Proteome Discoverer` and/or other open source projects such as [PeptideShaker](https://code.google.com/p/peptide-shaker/) and [OpenMS](https://github.com/OpenMS/OpenMS/wiki).  If you have access to commercial software, or the time to explore other open source software we would encourage you to do so.  For this particular analysis (tandem MS database search) our experience is that the results do not vary wildly between different analysis platforms.


#Experimental Background

When analyzing mass spectrometry data it is important to understand how the data was collected, including particulars of the sample prep, and the running of the mass spectrometer and its associated hplc system.  This is true to a much greater extent than with nucleotide sequencing data where the sequence reads themselves are often all that is needed.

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


#Data Formats and Pre-processing

The good news is that the Mass Spec community, including many instrument vendors have developed a standard file format for raw data [mzML](http://www.psidev.info/mzml_1_0_0%20).  The bad news is that many of the old formats are still in widespread use, and most instruments don't produce it natively.  The reference implementation of the mzML standard is a software suite called [ProteoWizard](http://proteowizard.sourceforge.net/). ProteoWizard includes a very handy tool called `msconvert` that is capable of converting raw data from most instruments into `mzML` or into one of many other formats.  In addition to format conversion, `msconvert` can also perform a wide variety of noise filtering and peak-picking functions to prepare data for analysis.  A typical pre-processing involves;

	1. Conversion from instrument .raw to mzML
	2. Peak picking on both MS1 and MS2 data using vendor-native peak picking routines (built in to msconvert)
	3. Denoising of MS2 data either by thresholding or (in this case) by keeping only the largest peaks withing a moving window
	4. Convert spectrum identifiers into a standardized format

####Exercise: Inspect and convert formats in Galaxy

Import data to a Galaxy workflow and then use the msconvert tool to convert it from mzML to mgf format. Mascot Generic Format (`mgf`) as its name suggests, is the data file format preferred by the `Mascot` search engine.  It is a simple text based format, and is usually used only for `MS/MS` scans.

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

In a perfect experiment we would obtain fragment ions for all the `b,y` pairs of each peptide.  If peaks can be unambiguously identified for all these pairs then the sequence of a peptide can simply be read off from the fragmentation spectrum itself.  Unfortunately this is almost never the case using current instrumentation, and the only practical method to determine the sequences of peptides and proteins present in a sample is to compare spectra with a database of potential proteins.  This `database` is usually just a `FASTA` formatted file containing amino acid sequences for all known proteins from your study organism.  Constructing this database is a crucial first step in any proteomics analysis because only peptide sequences present in the database will appear in the results.  This means that if you are searching for variants (eg differing by a single amino-acid) they must be explicitly included in the database. With this in mind, one might consider using a very large database such as the full content of the NCBI non-redundant database, but this is also highly problematic b


####Exercise: 