# Introduction

Welcome to the Learn Proteomics with Galaxy tutorial and wiki. 

The aim of this resource is to describe proteomics data analyses that can be accomplished via the Galaxy platform.  It consists of a series of wiki pages describing background concepts, as well as tutorials with exercises that demonstrate how to perform useful tasks by joining various tools together.  Since this is a github wiki, it is forkable and editable.  Corrections and additions are welcome!

## Tutorials

Tutorials combine background concept pages with practise steps and exercises.  In order to complete the tutorials you will need access to a galaxy instance with the [protk](http://github.com/iracooke/protk) proteomics tools installed.  You'll also need access to the [[sample data|SampleData]].  Preferably, your Galaxy admin will have installed this as a shared data library on your galaxy instance.

**Available Tutorials**

[[Identify Proteins from Tandem Mass Spec Data|TutorialIdentifyProteins]]
_Introduces fundamentals of protein database search_

[[Enhanced database search with Multiple Search Engines|TutorialMultiSearch]]
_A more advanced protein database search tutorial_

[[Using PeptideShaker and SearchGUI to search a custom protein database|TutorialPeptideShaker]]
_A practical introduction to database search using a tool that automates most steps and provides a graphical interface_

## Software

This wiki shows analyses that can be run using free software that works with the [Galaxy](http://galaxyproject.org/) platform.  At present, most of the software is based on the [Trans Proteomic Pipeline](http://en.wikipedia.org/wiki/Trans-Proteomic_Pipeline), [PeptideShaker](http://peptide-shaker.googlecode.com) and [ProteoWizard](http://proteowizard.sourceforge.net) software suites as well as the search engines [Mascot](http://www.matrixscience.com/search_form_select.html), [X!Tandem](http://www.thegpm.org/tandem/), [MS-GF+](http://proteomics.ucsd.edu/software-tools/ms-gf/), and [OMSSA](http://www.ncbi.nlm.nih.gov/pubmed/15473683). These have been selected because they are widely used, provides good results if used properly, and work well with Galaxy.