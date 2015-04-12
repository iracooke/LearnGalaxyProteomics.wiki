# Use PeptideShaker and SearchGUI to search a custom protein database

This tutorial introduces two very useful tools [SearchGUI](https://code.google.com/p/searchgui/) and [PeptideShaker](https://code.google.com/p/peptide-shaker/) that allow a comprehensive multi engine search and downstream statistical analyses to be performed in just two steps. These tools essentially automate the many steps illustrated in the [[Multiple Search Engine Tutorial|TutorialMultiSearch]].  In order to illustrate the use of this tool, imagine a scenario where you think you have purified a protein of interest among several bands on a gel.  You would like to cut out the band of interest and use Tandem Mass Spec to confirm that its amino acid sequence corresponds to what you expect. As is often the case in such experiments, the protein of interest has an amino-acide sequence that is not yet published, so searching standard databases such as Uniprot is not an option.   This tutorial covers all the tools required in this situation.

**Important Note:** In order to perform the later steps in this tutorial you will need to [download peptide shaker](https://code.google.com/p/peptide-shaker/).  This is a large file so if you haven't done it yet you should start downloading before you proceed.

### Step 1: Create a new history and import data

- Create a new history called "Peptide Shaker Tutorial"
- [[Import tutorial data|BGGalaxy#import-tutorial-data]] into the newly created history.  The dataset to import is  `MyProtein.mgf`.


### Step 2: Create a custom protein database

The amino acid sequence of our `in-house` protein is given below in `FASTA` format

	>MyProtein Really interesting mutant or splice variant we are working on
	MKWVTFISLLLLFSSAYSRGVFRRDTHKSEIAHRFKDLGEEHFKGLVLIAFSQYLQQCPF
	DEHVKLVNELTEFAKTCVADESHAGCEKSLHTLFGDELCKVASLRETYGDMADCCEKQEP
	ERNECFLSHKDDSPDLPKLKPDPNTLCDEFKADEKKFWGKYLYEIARRHPYFYAPELLYY
	ANKYNGVFQECCQAEDKGACLLPKIETMREKVLASSARQRLRCASIQKFGERALKAWSVA
	RLSQKFPKAEFVEVTKLVTDLTKVHKECCHGDLLECADDRADLAKYICDNQDTISSKLKE
	CCDKPLLEKSHCIAEVEKDAIPENLPPLTADFAEDKDVCKNYQEAKDAFLGSFLYEYSRR
	HPEYAVSVLLRLAKEYEATLEECCAKDDPHACYSTVFDKLKHLVDEPQNLIKQNCDQFEK
	LGEYGFQNALIVRYTRKVPQVSTPTLVEVSRSLGKVGTRCCTKPESERMPCTEDYLSLIL
	NRLCVLHEKTPVSEKVTKCCTESLVNRRPCFSALTPDETYVPKAFDEKLFTFHADICTLP
	DTEKQIKKQTALVELLKHKPKATEEQLKTVMENFVAFVDKCCAADDKEACFAVEGPKLVV
	STQTALA

To create a protein database containing this sequence

- Select the `Paste Sequences` tool under `Fasta Manipulation` in the tool menu in Galaxy.
- Paste the entire fasta entry for `MyProtein` (above) into the required box
- Check the box the append known cRAP sequences
- Select the option to modify identifiers for compatibility with SearchGUI/PeptideShaker.
- Run the tool and a new entry should appear in your history with the `MyProtein` sequence as well as other contaminant sequences
- Rename the database in your history from `Pasted Sequences` to `MyProteinDB`

Note that if you have several `in-house` sequences or you suspect that your protein might have an alternative sequence you should include all those in the database.  The tool will accept multiple sequences in the paste box provided they are in `FASTA` format.

### Step 3: Run the search

The SearchGUI program itself can be run directly on your desktop or laptop computer, but for anything other than small datasets this is not advisable.  Tandem MS database search on large datasets is a task that can reduce laptops and most desktops to smoke and ruin.  In this tutorial we will instead use Galaxy to run SearchGUI.  This means that all of the heavy lifting is done by high performance computers that are well suited to the task.

Run a basic SearchGUI search as follows;

- Select the `Search GUI` tool from the `MS MS Search` category in the tool menu.
- Choose `MyProteinDB` as the Protein Database and `MyProtein.mgf` as the input peak list (if desired multiple runs can be searched at once)
- Leave all other parameters at their defaults. 

Note that the Galaxy `Search GUI` tool allows quite detailed adjustment of parameters for each search engine.  By default it will search using [X!Tandem](), [MS-GF+](), [OMSSA]() and [Comet]()

