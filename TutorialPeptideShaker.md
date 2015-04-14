# Use PeptideShaker and SearchGUI to search a custom protein database

This tutorial introduces two very useful tools [SearchGUI](https://code.google.com/p/searchgui/) and [PeptideShaker](https://code.google.com/p/peptide-shaker/) that allow a comprehensive multi engine search and downstream statistical analyses to be performed in just two steps. These tools essentially automate the many steps illustrated in the [[Multiple Search Engine Tutorial|TutorialMultiSearch]].  In order to illustrate the use of this tool, imagine a scenario where you have run a gel and suspect that a particular band corresponds to a specific protein of interest.  You would like to cut out the band of interest and use Tandem Mass Spec to confirm that its amino acid sequence corresponds to what you expect. It is often the case in such experiments that the protein of interest has an amino-acid sequence that is not yet published, so searching standard databases such as Uniprot is not an option.   This tutorial covers all the tools required in this situation.

**Important Note:** In order to perform the later steps in this tutorial you will need to [download peptide shaker](https://code.google.com/p/peptide-shaker/).  This is a large file so if you haven't done it yet you should start downloading before you proceed.

### Step 1: Create a new history and import data

- Create a new history called "Peptide Shaker Tutorial"
- [[Import tutorial data|BGGalaxy#import-tutorial-data]] into the newly created history.  The dataset to import is  `TDP43.mgf`.


### Step 2: Create a custom protein database

The amino acid sequence of our protein is given below in `FASTA` format

	>TDP43
	MSEYIRVTEDENDEPIEIPSEDDGTVLLSTVTAQFPGACGLRYRNPVSQCMRGVRLVEGILHAPDAGWGN
	LVYVVNYPKDNKRKMDETDASSAVKVKRAVQKTSDLIVLGLPWKTTEQDLKEYFSTFGEVLMVQVKKDLK
	TGHSKGFGFVRFTEYETQVKVMSQRHMIDGRWCDCKLPNSKQSQDEPLRSRKVFVGRCTEDMTEDELREF
	FSQYGDVMDVFIPKPFRAFAFVTFADDQIAQSLCGEDLIIKGISVHISNAEPKHNSNRQLERSGRFGGNP
	GGFGNQGGFGNSRGGGAGLGNNQGSNMGGGMNFGAFSINPAMMAAAQAALQSSWGMMGMLASQQNQSGPS
	GNNQNQGNMQREPNQAFGSGNNSYSGSNSGAAIGWGSASNAGSGSGFNGGFGSSMDSKSSGWGM

To create a protein database containing this sequence

- Select the `Paste Sequences` tool under `Fasta Manipulation` in the tool menu in Galaxy.
- Paste the entire fasta entry for `TDP43` (including the identifier line and all sequence lines) into the required box
- Check the box the append known `cRAP` sequences
- Select the option to modify identifiers for compatibility with SearchGUI/PeptideShaker.
- Run the tool and a new entry should appear in your history with the `TDP43` sequence as well as a selection of contaminant sequences to act as a control
- Rename the database in your history from `Pasted Sequences` to `TDP43DB.fasta`

Note that if you have several `in-house` sequences or you suspect that your protein might have an alternative sequence you should include all those in the database.  The tool will accept multiple sequences in the paste box provided they are in `FASTA` format.

### Step 3: Cleanup Mass Spec data

The `TDP43.mgf` data file is an `mgf` formatted file produced by the `microTOF-Q`, which is a Bruker instrument.  Bruker like to embed non-standard information into their `mgf` files but this confuses all non-Bruker software.  The solution is to run the data through a tool called `Fix Bruker MGF` in Galaxy. 

- Select the `Fix Bruker MGF` tool from the `Other Proteomics tools` menu in Galaxy
- Choose `TDP43.mgf` as the input file and run the tool
- Rename the resulting output file in your history to `TDP43_fixed.mgf`

### Step 4: Run the search

The SearchGUI program itself can be run directly on your desktop or laptop computer, but for anything other than small datasets this is not advisable.  Tandem MS database search on large datasets is a task that can reduce laptops and most desktops to smoke and ruin.  In this tutorial we will instead use Galaxy to run SearchGUI, which in turn will run Tandem MS searches using many search engines on a server.  This means that all of the heavy lifting is done by high performance computers that are well suited to the task.

Run a basic SearchGUI search as follows;

- Select the `Search GUI` tool from the `MS MS Search` category in the tool menu.
- Choose `TDP43DB.fasta` as the Protein Database and `TDP43_fixed.mgf` as the input peak list
- Change the `Precursor ion tolerance` setting to `25 ppm`
- Change the `Fragment tolerance` setting to `0.1 Da`
- Select `Oxidation of m` as a variable modification and `Carbamidomethyl C` as a fixed modification
- Change the minimum charge to `1` and the maximum to `3`
- Leave all other parameters at their defaults. 

Note that by default the Galaxy `Search GUI` tool will search using [X!Tandem](http://www.thegpm.org/tandem/), [MS-GF+](http://proteomics.ucsd.edu/software-tools/ms-gf/), [OMSSA](http://pubchem.ncbi.nlm.nih.gov/omssa/) and [Comet](http://comet-ms.sourceforge.net/)


### Step 5: Run PeptideShaker

If everything went well with your SearchGUI step it should have produced a zip file containing the results of all the searches as well as a copy of the database used for searching. This zip file is used as input to the statistical analysis and protein inference tool, PeptideShaker.

Run PeptideShaker as follows;

- Select the `PeptideShaker` tool from the `MS MS Search` category in the tool menu
- Choose the output from your SearchGUI run as input
- Tell `PeptideShaker` that you would like to use `Advanced Filtering Options`. This should cause some additional options to appear.
- Specify the `Maximum Precursor Error` as `25 ppm`
- Under `Output options` select `Zip file for import to Desktop App`

### Step 6: Download results and import to Desktop App

One of the nicest aspects of using PeptideShaker/SearchGUI is that the end results can be downloaded and visualised using a rich Desktop client application.  At this point you should already have downloaded the [Peptide Shaker](https://code.google.com/p/peptide-shaker/) app.  Unzip / Extract the downloaded zip file and locate a file inside the resulting folder called `PeptideShaker-0.37.X.jar`.

To visualise your results using the Peptide Shaker desktop app;

- Download your `Peptide Shaker` results from Galaxy.  Save them as a `zip` file somewhere easy to locate (eg your Desktop or Downloads folder).
- Unzip/extract the `zip` file of your results and remember the location of the resulting folder.
- Launch the `Peptide Shaker` application by double-clicking its `jar` file
- After launching, `Peptide Shaker` may ask you about the location of `Resource Folders`. Leave these at their defaults (click OK)
- When given the opportunity, click `Open Project` as shown in the screenshow below

![Screenshot open project](PeptideShakerOpenProject.png)

- Navigate to the extracted folder containing your unzipped Galaxy results and locate a file with the extension `.cps`. Open this file with `Peptide Shaker`.  A window should open showing your results

![Screenshot overview](PeptideShakerOverview.png)

### Step 7: Examine Results using the PeptideShaker GUI

The `PeptideShaker` graphical interface provides comprehensive detail on the results of a tandem MS database search.  The app has good quality built-in help which can be accessed by clicking `?` icons wherever they appear.  Use the following exercises to help you get a feel for the information available.

###### Exercise 1

Examine the peptides supporting the identification of the `TDP43` protein using the `Overview` pane. Compare and contrast the peptide spectrum matches supporting a few peptides.  In particular, look at peptides with a very high confidence value and those with a low confidence value.

> In general terms what are the features of high scoring PSM's versus low scoring PSM's?

###### Exercise 2

Examine the overall sequence coverage for `TDP43` and compare it to the coverage obtained in publicly available experiments on [the GPMDB database](http://gpmdb.thegpm.org/~/dblist_label/label=ENSP00000240185&proex=-1)

> Is the coverage better or worse than typical? Are there regions of the sequence where we are unlikely to ever obtain good PSM's

###### Exercise 3

Switch from the `Overview` pane to to the `Spectrum ID's` pane. 

> Judging by the number of PSM's identified is there much benefit to using `PeptideShaker` versus individual search engines?











