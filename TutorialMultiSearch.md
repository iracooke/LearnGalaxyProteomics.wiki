# Improving Sensitivity with Multiple Search Engines

This tutorial demonstrates how to combine results from multiple search engines into a single analysis. The key to doing this is a program called `iProphet` which is described in the following [paper](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3237071/);

>Shteynberg, D.; Deutsch, E.; Lam, H.; Eng, J.; Sun, Z.; Tasman, 862 N.; Mendoza, L.; Moritz, R.; Aebersold, R.; Nesvizhskii, A. I. iProphet: 863 Multi-level integrative analysis of shotgun proteomic data improves 864 peptide and protein identification rates and error estimates. Mol. Cell. 865 Proteomics 2011, 10, No. M111.007690.

To demonstrate the effectiveness of this tool, we will also contruct a set of ROC curves describing the tradeoff between sensitivity and error for different search engines on their own compared with a combined search.  Unfortunately Galaxy doesn't yet have interactive plotting tools up to the task of making these curves ([its coming though](https://github.com/bgruening/galaxy-ipython)) so we will make them in [R](http://www.rstudio.com).


## Step 1: Organise your team

In order to run the required analyses in time you'll need to form groups of `3`.  Each person in the group will analyse the same file using a different search engine.  Actually the exercise uses four search engines `X!Tandem`, `MS-GF+`, `Mascot` and `OMSSA`, but you should already have the results for `X!Tandem` if you've completed the [[introductory protein identification tutorial|TutorialIdentifyProteins]]. At the end you'll combine your results using the sharing features of `Galaxy`.

Each member of the team should;

- Create a new workflow called `XXX Organelle Search` where `XXX` is replaced by the name of the search engine chosen by that team member.
- Use the [copy datasets](BGGalaxy#copy-datasets) feature of galaxy to copy the search database and `mgf` or `mzML` raw data files from the history created during the [[introductory protein identification tutorial|TutorialIdentifyProteins]] into this history. 

## Step 2: Run searches and Create pepXML files

For the most part, the same parameters can be used across all four search engines. For `MS-GF+` and `OMSSA` just leave all parameters at their defaults except those shown in the table below. These two engines produce `pepXML` files without any extra steps.

Parameter | MS-GF+ | OMSSA
--------- | ------ | -----
Search Database | UniprotMouseD_20140716 | UniprotMouseD_20140716
MSMS File | `OrganelleSample.mgf` | `OrganelleSample.mgf`
Variable Modifications | `Oxidation M` | `Oxidation M`
Fixed Modifications | `Carbamidomethyl C` | `Carbamidomethyl C`
Threads | `4` | NA

Running a `Mascot` search is slightly trickier because the search engine runs on a separate web server to Galaxy.  Consult your local `Mascot` admin for help, or skip this search engine.

- The database setting must exactly match the name of a database on our LTU Mascot server.  To make this easier choose `Database Type` - `Built-In` and then select the `Uniprot MouseD` database from the drop-down list. 
- To use the `La Trobe` university `Mascot` server enter `http://limsmascot.latrobe.edu.au/mascot/cgi/` into the `URL to cgi directory` setting.

Finally, convert `Mascot` search results to `pepXML`

- Select the `Mascot to pepXML` tool.
- Choose your Mascot results as input and select `Uploaded Fasta file` as the `Database Source`, and select the `UniprotMouseD_20140716.fasta` file from your history.
- Execute

## Step 3: Run Peptide Prophet

For `Mascot` this step is identical to [Step 8](TutorialIdentifyProteins#step-8-convert-raw-scores-to-probabilities) of the basic protein identification tutorial.
For `MS-GF+` and `OMSSA` it is important that you select the option to `Use decoys to pin down the negative distribution` when running `Peptide Prophet`.  This is an essential requirement for these search engines, but is not required for `X!Tandem` and `Mascot`.

**Important:** Don't forget to change the minimum probability threshold to 0.0. This will allow us to include all results (including very bad ones) in our sensitivity vs error plots.

###### Exercise

Process search results for `MS-GF+`, `OMSSA`, and `Mascot` through [[Protein Prophet|TutorialIdentifyProteins#step-9-perform-protein-inference]], and then convert to tabular.  How to do this is covered in the [[Introductory Protein Identification Tutorial|TutorialIdentifyProteins]].

> How many proteins are identified at a `5%` FDR by each search engine?
> Which search engine identifies the most proteins at this error rate?

## Step 4: Collect team results

First nominate a member of the team to collect the results from all four search engines. Take a note of this [team member's username](BGGalaxy#find-someones-exact-username).

1. The nominated team member should create a new History and name it "Organelle Multi-Search Collected"
2. Each other team member should [share their history](BGGalaxy#share-a-history) (the one containing their search engine results) with the nominated person.
3. The team member collecting results should now be able to [import these histories](BGGalaxy#import-a-history)
4. Once the histories are imported the nominated team member should [copy datasets](BGGalaxy#copy-datasets) from the imported histories in the history created in step 1.  The only datasets that need to be copied are the `Peptide Prophet` results from each search engine (in `pepXML` format, not tabular). 

**Optional:** After this point all of the exercises require the combined datasets.  You may choose to do this as a group (sharing the same computer).  Alternatively, repeat the steps above for each team member so that everyone has access to all of the required search engine results.

## Step 5: Examine search engine agreement

A very basic way to compare and/or combine results from multiple search engines is to create a venn diagram, showing the degree of overlap between PSM's identified using each algorithm.  To do this we first create a tabular file combining all peptides identified by all engines.  This can then be fed into the Venn diagram tool in Galaxy.

1. Select the `pepXML to Tabular` tool
2. Enable [[multi-file inputs|BGGalaxy#multi-file-inputs]] for the `Input File:` parameter, and then select all `4` of the peptide prophet results (one for each search engine).  Then click `Execute`
3. In order to join these `4` tables together we must first remove the header line from `3` of them. Do this using the `Remove beginning of a file` tool from the `Text Manipulation` menu.  After selecting this tool, enable [[multi-file inputs|BGGalaxy#multi-file-inputs]], and `3` of the `4` tabular results from the previous step as input. Type `1` in the number of lines to remove.
4. Select the `Concatenate Datasets` tool from the `Text Manipulation` menu. 
5. Select the only tabular file whose header line was not removed as the first dataset.  Then click `Add New Dataset` three times to add the three datasets which header lines removed. `Execute`
6. Check that the output from step 5 has a single header line at the top




## Step 6: Use `iProphet` to combine search engine results






