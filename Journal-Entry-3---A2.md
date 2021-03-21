Entry 2: Assignment 2
=======

### My activity

* Objective: Conduct differential expression analysis with your normalized expression set from Assignment #1. Run a thresholded gene set enrichment analysis on the significantly up & down-regulated gene sets. Interpret the outcome.

* Time estimated: 30 h; taken 40 h; date started: 2021-03-14; date completed: 2021-03-21

### Progress

* <u>Activity 1: Define model design to be used to calculate differential expression<br>
1) Define the model by <code>model_design <- model.matrix(~0 + samples$gene) <br>
2) Fit the model and calculate differential expression using <code>glmQLFTest <br>

* <u>Activity 2: Calculate P-Value for each gene and do correction<br>
1) Do calculation and BH correction automatically by <code>topTags(fit2,sort.by = "PValue", n = nrow(normalized_counts)) <br>
2) Set the threshold for significant expression as P-Value < 0.05 <br>
3) Get the amount the genes that pass the BH correction by <code>length(which(output_hits$table$FDR < 0.05)) <br>

* <u>Activity 3: Draw MA plot for the amount of differentially expressed genes <br>
1) Set "HDAC5","WNT10B","GAPDH","MMP7" as gene of interest <br>
2) Plot MA plot by <code>plot(output$logCPM, output$logFC, main = "MA plot", xlab = "logCPM", ylab = "logFC", col="grey") <br>
3) Label points of genes of interest and add a legend <br>

* <u>Activity 4: Plot tophit heatmap <br>
1) Set the threshold of being tophits as P-Value < 0.000005 because there are 6037 genes with P-Value < 0.01 and this quantity is not suitable for being tophits. As I narrow down the value to 0.000005, still 1524 genes passed the threshold, but this number is reasonable.<br>
2) Plot the heatmap <br>
3) Clearly, the heatmap demonstrates the down-regulation effect of the knowdown of HOXC-AS3 ASO and YBX1 <br>

* <u>Activity 5:  Thresholded over-representation analysis <br>
1) Get the list of significantly up & down-regulated genes by <code>rownames(output)[which(output_hits$table$PValue < 0.000005 & output_hits$table$logFC > 0)] <br>
2) Get the list of the whole expression set <br>
3) Save the three lists by <code>write.table <br>
4) Go to DAVID, upload three lists, select OFFICIAL_GENE_SYMBOL as the annotation source <br>
5) Run the analysis and select "GAD_DISEASE" "GAD_DISEASE_CLASS" "UP_KEYWORDS" categories that present "disease specific enrichment" "disease class enrichment" and "functional keyword enrichment" respectively <br>
6) Compare results for the three gene sets and interpret <br>

### Conclusion and outlook
* The result not only supports the original paper by showing the tumorigenesis role of HOXC-AS3 and YBX1, but also suggests ovarian cancer and breast cancer as two other potential cancers mediated by the two gene interaction. This outcome is supported by several papers available online, citations are in the notebook.
* For the next assignment, I am going to do the non-threshold analysis to see if the result changes.
* Link to the assignment [Rmarkdown](https://github.com/bcb420-2021/Yutong_Chen/blob/main/BCB420_A2.Rmd)
* Link to the assignment [Notebook html](https://rpubs.com/tracyt1117/bcb420_a2)