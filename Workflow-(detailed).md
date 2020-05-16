The general workflow of LepMak3r is:
1. ParentCall2
2. SeparateChromosomes2 
3. JoinSingles2ALL
4. OrderMarkers2
5. Trim ends
6. OrderMarkers2
7. Calculate Distances/Intervals

However, with Snakemake involved, there are a lot more rules that each do specific things. So, let's dive in:

1. `parentcall`
Merges your pedigree file with your filtered VCF file to create a `data_call.gz` file.

2. `filtering`
Filters the data from `parentcall` with data tolerance value. You are prompted for this value in the console, but this will likely change in the future.

3. `separatechromosomes`
Create maps over a range of LOD score values that you have specified in the `config.yaml` file. By default, it's set to `distortionLod=1`. Maps will be output into the `maps.splitchrom` folder. 

4. `mapsummary`
A summary file maps.summary.txt will be created combining the summaries of all the maps generating into a single file text file for easy assessment.

5. `joinsingles`
You are prompted in the console for the map you would like to use for the remainder of the pipeline. The parameters for this are currently hard-coded into the rule (`lodLimit=10`,`lodDifference=2`, and `iterate=1`) and can be changed in `generate_map.smk`.This map will be ran through `joinSingles2ALL` with those parameters and output as `map.master` in the project directory. A log of your choice will be in `maps.splitchrom/chosen.map`.

6. `ordermarkers`
