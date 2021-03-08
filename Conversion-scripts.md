##  lepmap2allmaps
This is a python script included in the repository but not used by LepMak3r. The script converts Lep-Map3 distances output into ALLMAPS format. Run it without arguments to see the usage text. Note: LepMak3r does not run ALLMAPS, so please explore the documentation for ALLMAPS found [here](https://github.com/tanghaibao/jcvi/wiki/ALLMAPS).

## lepmap2anchor

There is another bundled script called `lepmap2anchor` that, as the name implies, uses the outputs of LepMak3r and performs file conversions into Lep-Anchor formats. The underlying heavy-lifting is done using the guide provided by Pasi Rastas on the [Lep-Anchor wiki page](https://sourceforge.net/p/lep-anchor/wiki/Home/), and it's packed together into a single callable script that should hopefully automate the process for you. If you're working out of a directory in which you ran LepMak3r, then things should work out of the box without issue so long as you have Lep-Anchor installed in your `/bin/` directory. Since LepMak3r is exclusively for Lep-Map3, I do not provide auto-installation for Lep-Anchor. If it is installed in a place other than /bin/, then you will need to edit the commands on lines 20, 25, and 27 to reflect the locations of the modules.

Unlike `lepmap2allmaps`, lepmap2anchor requires a single argument (without flags), which is your genome assembly that was used for the VCF file used for the linkage map. If you run `lepmap2anchor` without arguments, you will be greeted with this usage text:
```
This script will create Lep-Anchor inputs from LepMap3 output files.
Requires the reference genome as the only argument.

 [usage]: lepmap2anchor genome.fasta
```
Otherwise, the script is written to be verbose and the terminal output should look like:
```
$ lepmap2anchor ./genome.fasta

1) Calculating contig sizes from genome.fasta.....done!

2) Using CleanMap module on generated mapfile.....done!

3) Using Map2Bed module to convert cleaned mapfile.....done!

4) Creating interval input files for 24 chromosomes.....done!
```
And the resulting files will be created in a folder named LepAnchor that will look like this:
```
LepAnchor
├── bedfiles
│   └── map.bed
├── cleanMap.input
├── LepAnchor_snps.txt
├── map.clean
├── order.10.input
├── order.11.input
├── order.12.input
├── order.13.input
├── order.14.input
├── order.15.input
├── order.16.input
├── order.17.input
├── order.18.input
├── order.19.input
├── order.1.input
├── order.20.input
├── order.21.input
├── order.22.input
├── order.23.input
├── order.24.input
├── order.2.input
├── order.3.input
├── order.4.input
├── order.5.input
├── order.6.input
├── order.7.input
├── order.8.input
├── order.9.input
├── oriented
└── genome.fasta.sizes
```

## popmap2pedigree
If you have a simple single-family cross, you can use `popmap2pedigree` to convert your [Stacks](https://catchenlab.life.illinois.edu/stacks/) or [dDocent](https://www.ddocent.com) generated popmap file into a LepMap3-compliant pedigree file. Make sure your popmap is a **tab-separated** two-column text file with the first column of sample names and the second column of `parent` or `progeny` designations:
```
sample_1<tab>parent
sample_2     parent
f1_001     progeny
f1_002     progeny
f1_003     progeny
etc...
```
So long as the parents are designated `parent`, it doesn't matter what progeny are designated as. Go wild 😃

(... but like, not too wild)