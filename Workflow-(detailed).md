The general workflow of LepMak3r is:
1. ParentCall2
2. SeparateChromosomes2 
3. JoinSingles2ALL
4. OrderMarkers2
5. Trim ends
6. OrderMarkers2
7. Calculate Distances/Intervals

However, with Snakemake involved, there are a lot more rules that each do specific things. So, let's dive in to each rule and what it does:

### 1. parent_call
Merges your pedigree file with your filtered VCF file to create a `data_call.gz` file.

### 2. filtering
Filters the data from `parentcall` with data tolerance value. You are prompted for this value in the console, but this will likely change in the future.

### 3. separate_chromosomes
Create maps over a range of LOD score values that you have specified in the `config.yaml` file. By default, it's set to `distortionLod=1`. Maps will be output into the `maps.splitchrom` folder. 

### 4. map_summary
A summary file maps.summary.txt will be created combining the summaries of all the maps generating into a single file text file for easy assessment.

### 5. join_singles
You are prompted in the console for the map you would like to use for the remainder of the pipeline. The parameters for this are currently hard-coded into the rule (`lodLimit=10`,`lodDifference=2`, and `iterate=1`) and can be changed in `generate_map.smk`.This map will be ran through `joinSingles2ALL` with those parameters and output as `map.master` in the project directory. A log of your choice will be in `maps.splitchrom/chosen.map`.

### 6. order_markers
Order your markers into positions among your linkage groups based on the map you chose. You will need to specify the the number of linkage groups and number of iterations in the `config.yaml`. I would recommend 100 iterations or more, as my own work sometimes revealed that the 100th iteration had the best likelihood. Ordering 25,000 markers across 24 linkage groups 100x on 24 processors should take between 1 and 2 days. That's an oddly specific example, but that's the data it was tested on. 

### 7. order_summary
Pulls out all the likelihoods from every iterations of every linkage group and sorts them by group into `likelihoods.summary`. Also runs an R script to provide some summary information on the recombination information into `recombinations.summary`

### 8. find_bestlikelihoods
Using the likelihoods isolated from `order_summary`, creates a file `best.likelihoods` that list the best iteration for each linkage group.

### 9. trim_edge_clusters
Uses `LepMak3rQA.r` to trim the best ordered maps. The script will install Dplyr locally if it's not found on the system, and by default will examine the first *X*% and last *X*% of markers along a linkage group and remove marker clusters that are greater than *N*cM away from the next markers (both *X* and *N* need to be configured in the `config.yaml`, but 15 and 10 are reasonable values). It's a mechanism to identify and remove clusters of ambiguously ordered markers. Trimmed linkage maps will be created, along with `trim.summary` identifying all the markers that were removed via filtering. Along with a filtered map for each linkage group, the trimming script will generate a file containing the names of the markers removed and a pdf with a visualization of the mapping and which markers were removed. Here is an example of one of those plots:
![trimming plot example](https://github.com/pdimens/LepMak3r/blob/master/misc/trim_example.png)
These are fairly simple plots, but they feature the name of the linkage group and iteration on the Y-axis (ordered.linkage.iteration), and the markers that were removed from the male and female maps appearing as red crossed out circles. 