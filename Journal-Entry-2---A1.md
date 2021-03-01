
Entry 2: Assignment 1
=======

### My activity

* Objective: Choose a proper expression dataset and process it to get ready for subsequent assignments.

* Time estimated: 20 h; taken 25 h; date started: 2021-02-20; date completed: 2021-03-01

### Progress

* <u>Activity 1: Select an expression dataset that fulfills the assignment requirement<br>
1) Select an expression dataset that fulfills the assignemnt requirement<br>
2) Set filters as Homo sapien, RNAseq, from recent 5 years etc. And finally chose GSE119021<br>
3) Uploaded to student wiki and got approved<br>


* <u>Activity 2: Clean and map the dataset<br>
1) Download dataset using <code>getGEOSuppFiles('GSE119021') <br>
2) Get original count number using <code>dim <br>
3) Assess overall data quality by assigning two groups - sample & replicate - control and test conditions are well defined. <br>
4) Eliminate genes that contain any "zero" count columns using <code>rowSums(cpms >1) >=12 <br>
5) Summarize filtered count number again using <code>dim <br>
6) Then calculate frequency of genes and sort them in an increasing manner to check if there is any duplicates using <code>knitr::kable(table(GSE119021_exp_filtered$AccID)[1:10], format="html") <br>

* <u>Activity 3: Plotting <br>
1) Draw boxplot & density plot of original counts <br>

* <u>Activity 4: Normalization<br>
1) Using TMM normalization by function <code>edgeR::DGEList and edgeR::calcNormFactors <br>
2) Calculate normalized count number using <code>dim <br>
3) Plot normalized boxplot and density plot - Yes! Normalized!<br>
4) Draw MDS plot - samples are separated in a normalized configuration which means the normalization works <br>
  
### Conclusion and outlook
* Learned how to search for ideal dataset, how to process dataset to implement into research (map and clean), how and why to normalize data, whether to remove outlier or not, etc.
* The dataset is well-prepared for subsequent study.
* Link to the assignment [notebook](https://github.com/bcb420-2021/Yutong_Chen/blob/main/BCB420_A1.Rmd)