# Improving Sensitivity with Multiple Search Engines

This tutorial demonstrates how to combine results from multiple search engines into a single analysis. The key to doing this is a program called `InterProphet` (also called `iProphet`) which is described in [this paper](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3237071/)

To demonstrate the use of this tool we will run four searches using different search engines, examine the results of each engine on it's own, and compare this with a result that combines them all.

### Step 1: Organise your team

In order to run the required analyses in time you'll need to form groups of `2`.  Each person in the group will analyse the same file using different search engines.  The exercise uses four search engines `X!Tandem`, `MS-GF+`, `Mascot` and `OMSSA`. At the end you'll combine your results using the sharing features of `Galaxy`.  One person should run analyses using `X!Tandem` and `Mascot` and the other `MS-GF+` and `OMSSA`.

Each member of the team should;

- Create a new history called `XXX Organelle Search` where `XXX` is replaced by the name of the search engine chosen by that team member.
- [[Import tutorial data|BGGalaxy#import-tutorial-data]] into the newly created history.  The datasets to import are `OrganelleOrbiBPIFilter` and `UniprotMouseD_20140716.fasta`.
- If working in groups of `2` you will each need to run a second search engine.  Once your first search is running repeat the steps above to create another history for your second engine.  You can switch between histories easily by selecting [[Saved Histories|BGGalaxy#saved-histories]] from the history options menu.

### Step 2: Run searches and Create pepXML files

For the most part, the same parameters can be used across all four search engines. In all cases the input `MS/MS` file should be the `OrganelleOrbiBPIFilter` file, but this will need to be converted to `mgf` for `Mascot` and `OMSSA`.  The table below shows some important parameters.  Other parameters should be left at their defaults.

Parameter Name | Value
--------- | ------ 
Search Database | UniprotMouseD_20140716 (Except `Mascot`)
Variable Modifications | `Oxidation M`
Fixed Modifications | `Carbamidomethyl C`
Precursor ion tolerance | `10 ppm`
Fragment ion tolerance | `0.5 Da`
Threads | `8` or `NA`

Running a `Mascot` search is slightly trickier because Mascot runs on a separate server and maintains it's own collection of search databases.

- The database setting must exactly match the name of a database on our LTU Mascot server.  To make this easier choose `Database Type` - `Built-In` and then select the `Uniprot MouseD` database from the drop-down list. 
- To use the `La Trobe` university `Mascot` server enter `http://limsmascot.latrobe.edu.au/mascot/cgi/` into the `URL to cgi directory` setting.

To Convert `Mascot` search results to `pepXML`

- Select the `Mascot to pepXML` tool.
- Choose your Mascot results as input and select `Uploaded Fasta file` as the `Database Source`, and select the `UniprotMouseD_20140716.fasta` file from your history and click `Execute`

Also convert `X!Tandem` results to `pepXML` using the `tandem to pepXML` tool.  Both `MS-GF+` and `OMSSA` produce `pepXML` directly so no conversion is required in those cases

### Step 3: Run Peptide Prophet

This step is identical to [Step 7](TutorialIdentifyProteins#step-7-convert-raw-scores-to-probabilities) of the basic protein identification tutorial.

###### Exercise 1

> How many peptides are identified with peptide prophet probability better than 0.99 by each search engine?

> How many decoys are included in the identified set of PSM's for each search engine?

###### Exercise 2

Process search results for each search engine through [[Protein Prophet|TutorialIdentifyProteins#step-8-perform-protein-inference]], and then convert to tabular.  How to do this is covered in the [[Introductory Protein Identification Tutorial|TutorialIdentifyProteins]].

> How many proteins are identified at better than 0.99 protein prophet probability by each search engine?

### Step 4: Collect team results

Each team member should take a note of the [galaxy username](BGGalaxy#find-someones-exact-username) for each other member.

1. Each team member should [share their histories](BGGalaxy#share-a-history) containing the searches they did with all other members of the team.
2. Each team member should now be able to [import the histories](BGGalaxy#import-a-history) of other team members
3. Each team member should create another new history called "Organelle Multi-search Collected".
4. Use the [copy datasets](BGGalaxy#copy-datasets) feature in Galaxy to copy the `Peptide Prophet` results (in `pepXML` format) from each search engine into the new history named "Organelle Multi-search Collected". 

At this point each team member should have all the required datasets to proceed with the remaining exercises on their own.

### Step 5: Examine search engine agreement

In order to cross examine the PSM's identified by each search engine we need to join together the `4` pepXML outputs into a single tabular file. This can then be used as input to a `Venn` diagram tool.  This is a somewhat tedious process so it's best to automate it with a workflow.  You can find and use this workflow as follows;

- Select the `Shared Data` menu in Galaxy and then click `Published Workflows`
- You should see a workflow called `Join4PepXMLs`.  Import this workflow by clicking its icon and selectin `import`
- Now click the `Workflow` menu in Galaxy and find the `imported: Join4PepXMLs` workflow.
- Click the workflow and select `Run`
- Populate the `4` workflow inputs with the `4` pepXML files produced in the team exercise and click `Run`.

The result of the workflow should be an html file that can be viewed by clicking the eye icon.  This should produce a nice interactive venn diagram.

![Vennt Screenshot](VenntScreenshot.png)

Play around with this tool to get a feel for the degree of agreement between search engines.  Try varying the `FDR Threshold` parameter and also try clicking on the numbers in the sections of the `Venn Diagram` to see the relevant subsets of proteins.

>Click the centre of the Venn Diagram to view a list of proteins identified by all engines. Are there many decoys in this list?

>Click various edges of the Venn Diagram to view proteins uniquely identified by one engine. Do these lists contain many decoys?

**Note1:** The Vennt tool was designed to view quantitative results and shows a `logFC` value at the bottom.  For this exercise the only relevant item in the bottom table is the protein id.

**Note2:** The numbers you see in this tool will be somewhat different from those obtained by filtering all entries. This is because peptides from different charges have been collapsed into a single entry for the Venn diagram.

**Browser Troubles:** With certain browser settings the Vennt tool will not display in Galaxy.  If this happens, try enabling 'unsafe javascript' in your browser. Alternatively, try changing your web browser, and finally, if that fails downloading the `Vennt` output to your desktop.  Unzip it and open it using your browser directly.



### Step 6: Use InterProphet to combine search engine results

While it's somewhat interesting to note the differences in numbers of peptides identified by each engine, this diversity isn't very useful in downstream analyses, or when reporting results for a publication. `InterProphet` provides a way to integrate these analyses into a single result by updating peptide identification probabilities based on multiple lines of evidence.  This evidence can include alternative search engines, or could also include replicate runs on the same sample.

1. Select the `Interprophet` tool from the 	`Trans Proteomic Pipeline` menu in Galaxy
2. As inputs, select all four of the `pepXML` files produced by running `Peptide Prophet` on the various search engines.
3. Change the `Probability Threshold` to 0.0 and `Threads` to `4`. Click `Execute` to run the tool.

The `InterProphet` tabular output file contains updated probabilities for `PSMs` from all the search engines. Look at it by clicking the `Eye` icon in galaxy.  You should see that there are now numbers in the `interprophet_prob` column. 

### Step 7: Run ProteinProphet

The native output from `InterProphet` is a `pepXML` file containing probabilities that can be fed into `ProteinProphet` just like a `pepXML` file from a single search engine.  To run this analysis;

1. Select the `Protein Prophet` tool from Galaxy
2. Choose the `InterProphet` `pepXML` output.
3. Check the box that says `Inputs and from iProphet` and click `Execute`
4. Convert the resulting `protXML` to tabular using the `protXML to Table` tool.

###### Exercise 3

> How many Proteins are identified with protein prophet probabilities of greater than 0.99?

> How does this compare with the results of individual search engines?


# Conclusions

After looking at the numbers of proteins identified by different search engines one might be tempted to make a quick judgement about which engine is better than others.  Before you make such a judgement however you might want to try re-running the tutorial using alternative data.  Our experience is that different search engines perform better with different datasets, and that the following factors play a role;

- Dataset pre-processing.
- Overall dataset, and database size.
- Instrument type

###### Exercise 4 : Using qTOF data (Optional)

To get a feel for search engine results look on a different dataset, try rerunning this tutorial using the `OrganelleQTOF` sample dataset (Found in the `Tutorial` shared data repository).

This dataset comes as an `mgf` file, and was created on a Bruker `microTOF-Q` instrument.  It produces far fewer `MS/MS` spectra than the `Orbitrap Elite`, but because they are `TOF` spectra they have a higher mass accuracy.  The parent ion mass accuracy of the `microTOF` is lower than the `Orbitrap`.  When running searches be sure to adjust these parameters.  In addition, it's important to perform some data cleaning on the `mgf` file. This is because Bruker software adds non-standard information to the file that is not understood by all non-bruker tools.

- Prepare the `mgf` input data by running it through the `Fix Bruker mgf` tool which is under `Other Proteomics Tools`.
- Name the fixed `mgf` file `OrganelleFixed.mgf`

Other parameter changes for the `OrganelleQTOF` data

Parameter Name | Value
--------- | ------ 
Variable Modifications | `Oxidation M`
Fixed Modifications | `Carbamidomethyl C`
Precursor ion tolerance | `25 ppm`
Fragment ion tolerance | `0.05 Da`
Threads | `8` or `NA`
Instrument | `TOF` (MS-GF) or `ESI-QUAD-TOF` (Mascot)
Charges | `1+,2+ & 3+`



