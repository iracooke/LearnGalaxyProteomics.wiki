# Improving Sensitivity with Multiple Search Engines

This tutorial demonstrates how to combine results from multiple search engines into a single analysis. The key to doing this is a program called `InterProphet` (also called `iProphet`) which is described in the following [paper](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3237071/);

>Shteynberg, D.; Deutsch, E.; Lam, H.; Eng, J.; Sun, Z.; Tasman, 862 N.; Mendoza, L.; Moritz, R.; Aebersold, R.; Nesvizhskii, A. I. iProphet: 863 Multi-level integrative analysis of shotgun proteomic data improves 864 peptide and protein identification rates and error estimates. Mol. Cell. 865 Proteomics 2011, 10, No. M111.007690.

To demonstrate the effectiveness of this tool, we will also contruct a set of ROC curves describing the tradeoff between sensitivity and error for different search engines on their own compared with a combined search.  Unfortunately Galaxy doesn't yet have interactive plotting tools up to the task of making these curves ([its coming though](https://github.com/bgruening/galaxy-ipython)) so we will make them in [R](http://www.rstudio.com).


## Step 1: Organise your team

In order to run the required analyses in time you'll need to form groups of `4`.  Each person in the group will analyse the same file using a different search engine.  The exercise uses four search engines `X!Tandem`, `MS-GF+`, `Mascot` and `OMSSA`. At the end you'll combine your results using the sharing features of `Galaxy`.

Each member of the team should;

- Create a new workflow called `XXX Organelle Search` where `XXX` is replaced by the name of the search engine chosen by that team member.
- [[Import tutorial data|BGGalaxy#import-tutorial-data]].  The datasets to import are `OrganelleQTOF.mgf` and `UniprotMouseD_20140716.fasta`.

The `mgf` dataset for this tutorial was created on a Bruker `microTOF-Q` instrument.  It produces far fewer `MS/MS` spectra than the Orbitrap Elite, but because they are `TOF` spectra they have a higher mass accuracy.  The parent ion mass accuracy of the `microTOF` is lower than the `Orbitrap`.  When running searches be sure to adjust these parameters (see Step 2 for details).  In addition, it's important to perform some data cleaning on the `mgf` file. This is because Bruker software adds non-standard information to the file that is not understood by all non-bruker tools.

- Prepare the `mgf` input data by running it through the `Fix Bruker mgf` tool which is under `Other Proteomics Tools`.
- Name the fixed `mgf` file `OrganelleFixed.mgf`

## Step 2: Run searches and Create pepXML files

For the most part, the same parameters can be used across all four search engines. The table below shows parameters that should be altered from their defaults.

Parameter | MS-GF+ | OMSSA | X!Tandem | Mascot
--------- | ------ | ----- | -------- | ------
Search Database | UniprotMouseD_20140716 | UniprotMouseD_20140716 | UniprotMouseD_20140716 | See Below
MSMS File | `OrganelleSample.mgf` | `OrganelleSample.mgf` | `OrganelleSample.mgf` | `OrganelleSample.mgf`
Variable Modifications | `Oxidation M` | `Oxidation M` | `Oxidation M` | `Oxidation M`
Fixed Modifications | `Carbamidomethyl C` | `Carbamidomethyl C` | `Carbamidomethyl C` | `Carbamidomethyl C`
Precursor ion tolerance | `25 ppm` | `25 ppm` | `25 ppm` | `25 ppm`
Fragment ion tolerance | `0.05 Da` | `NA` | `0.05 Da` | `0.05 Da`
Threads | `8` | NA | `8` | NA
Instrument | `TOF` | NA | NA | `ESI-QUAD-TOF`
Peptide Charge | NA | NA | NA | `1+,2+ and 3+`

Running a `Mascot` search is slightly trickier because Mascot runs on a separate server and maintains it's own collection of search databases.

- The database setting must exactly match the name of a database on our LTU Mascot server.  To make this easier choose `Database Type` - `Built-In` and then select the `Uniprot MouseD` database from the drop-down list. 
- To use the `La Trobe` university `Mascot` server enter `http://limsmascot.latrobe.edu.au/mascot/cgi/` into the `URL to cgi directory` setting.

To Convert `Mascot` search results to `pepXML`

- Select the `Mascot to pepXML` tool.
- Choose your Mascot results as input and select `Uploaded Fasta file` as the `Database Source`, and select the `UniprotMouseD_20140716.fasta` file from your history.
- Execute

Also convert `X!Tandem` results to `pepXML` using the `tandem to pepXML` tool.  Both `MS-GF+` and `OMSSA` produce `pepXML` directly so no conversion is required in those cases

## Step 3: Run Peptide Prophet

For `Mascot` this step is identical to [Step 8](TutorialIdentifyProteins#step-8-convert-raw-scores-to-probabilities) of the basic protein identification tutorial.
For `MS-GF+` and `OMSSA` it is important that you select the option to `Use decoys to pin down the negative distribution` when running `Peptide Prophet`.  This is an essential requirement for these search engines, but is not required for `X!Tandem` and `Mascot`.

**Important:** Don't forget to change the minimum probability threshold to 0.0. This will allow us to include all results (including very bad ones) in our sensitivity vs error plots.

###### Exercise

Process search results for `MS-GF+`, `OMSSA`, and `Mascot` through [[Protein Prophet|TutorialIdentifyProteins#step-9-perform-protein-inference]], and then convert to tabular.  How to do this is covered in the [[Introductory Protein Identification Tutorial|TutorialIdentifyProteins]].

> How many proteins are identified at a `1%` FDR by each search engine?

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
2. Enable [[multi-file inputs|BGGalaxy#multi-file-inputs]] for the `Input File:` parameter, and then select all `4` of the peptide prophet results (one for each search engine).
3. Be sure to tick the box that says `Print inverted probabilities` and then click `Execute`
4. In order to join these `4` tables together we must first remove the header line from `3` of them. Do this using the `Remove beginning of a file` tool from the `Text Manipulation` menu.  After selecting this tool, enable [[multi-file inputs|BGGalaxy#multi-file-inputs]], and `3` of the `4` tabular results from the previous step as input. Type `1` in the number of lines to remove.
5. Select the `Concatenate Datasets` tool from the `Text Manipulation` menu. 
6. Select the only tabular file whose header line was not removed as the first dataset.  Then click `Add New Dataset` three times to add the three datasets which header lines removed. Run the tool and then check the resulting file. Its first few rows should look something like this;
	
		>protein	peptide	assumed_charge	calc_neutral_pep_mass	neutral_mass	retention_time	start_scan	end_scan	search_engine	raw_score	peptideprophet_prob	interprophet_prob
		>sp|P63038|CH60_MOUSE	TALLDAAGVASLLTTAEAVVTEIPKEEK	3	2839.542989935298	2840.50942059936		1486	1486	MS-GF+	1.5649797E-18	0.0	
		>sp|Q8BWT1|THIM_MOUSE	VPPETIDSVIVGNVMQSSSDAAYLAR	3	2718.35317059936	2719.330038275141		1384	1384	MS-GF+	1.3198021E-16	0.0	
		>sp|Q8C196|CPSM_MOUSE	CEMASTGEVACFGEGIHTAFLK	3	2414.070333685298	2414.053121771235		966	966	MS-GF+	4.0255868E-16	0.0	

7.  Now select the `Vennt Venn Diagram` tool from the `Vis Tools` menu. Select the tabular file produced in step 6 as input and leave all other options at their defaults.  Click `Execute`.

The result of the `Vennt` tool should be an html file that can be viewed by clicking the eye icon.  This should produce a nice interactive venn diagram.

![Vennt Screenshot](VenntScreenshot.png)


Play around with this tool to get a feel for the degree of agreement between search engines.  Try varying the `FDR Threshold` parameter and also try clicking on the numbers in the sections of the `Venn Diagram` to see the relevant subsets of proteins.

>Click the centre of the Venn Diagram to view a list of proteins identified by all engines. Are there many decoys in this list?
>Click various edges of the Venn Diagram to view proteins uniquely identified by one engine. Do these lists contain many decoys?

**Note:** The Vennt tool was designed to view quantitative results and shows a `logFC` value at the bottom.  For this exercise the only relevant item in the bottom table is the protein id.

**Browser Troubles:** With certain browser settings the Vennt tool will not display in Galaxy.  If this happens, try changing your web browser and if that fails or is not possible try downloading the `Vennt` output to your desktop.  Unzip it and open it using your browser directly.


## Step 6: Use `InterProphet` to combine search engine results

Simply looking at sets of peptides identified by one or more search engines is a relatively crude way to integrate results from multiple engines.  For example, if you require that a peptide be identified by all engines you are likely to have a low false positive rate, but will also throw away many correct results.  The `Interprophet` tool provides a statistically sound method for updating probabilities on peptide identifications based on multiple lines of evidence.  This evidence can include alternative search engines, or could also include replicate runs on the same sample.


1. Select the `Interprophet` tool from the 	`Trans Proteomic Pipeline` menu in Galaxy
2. As inputs, select all four of the `pepXML` files produced by running `Peptide Prophet` on the various search engines.
3. Change the `Probability Threshold` to 0.0 and `Threads` to `4`. Click `Execute` to run the tool.


