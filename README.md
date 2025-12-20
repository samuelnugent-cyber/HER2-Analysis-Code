# Breast Cancer HER2 Amplification Analysis
This project is analysing the effects of HER2 amplification in breast cancer.

## Data
The data is taken from the BRCA TRGA pan atlas.
The CNA file has copy number alterations.
The RNA file contains the gene sequences.
The first step is to untar the dataset.
## Results
### Exploratory Data Analysis
After this, some exploratory analysis is done using histograms of Age at Diagnosis, stages of cancer, survival status and overall survival.
Then, to compare the different subtypes of BRCA, another histogram was created with the count for each group.

### Differential Gene Analysis
The first step is to create an assay to scan for biomarkers.
Following this, to line up the patients’ IDs across all the different datasets.
Then, to create metadata of the ERBB2 and classify the patients as either amplified or not amplified.
Finally, comparing the different patients with amplified or not amplified and at what stage of cancer.

As this is a differential gene analysis, DESEQ2 is created using the count data from the RNA file, with the column data and the metadata created, and finally, the analysis of ERBB2 as the dependent variable.

Then, to extract the 10 most statistically significant values.

### Pathway Mapping
#### Genome Wide Annotation
As the results have little meaning by themselves selves the use of org.hs.eg.db database to compare the results with human genes.
Using the values with a p-value less than 0.05 from the DESeq analysis, both the over- and under-expressed genes can be compared.

### Pathway Enrichment Analysis
#### KEGG
KEGG is used to implement gene expression analysis by also taking the genes with p-values below 0.05 and comparing them to different pathways.
The same analysis can be done with both over- and under-expressed.

#### Reactome 
Reactome is a similar tool but covers a bigger overview of human genes.
The same analysis can be done for both over- and under expressed pathways

#### Cluster Analysis
If you want to see if any of the pathways are related or cluster together.
A simple dot plot can be done, adjust the code for over or under and which pathway database you're using.

### Principal Components Analysis
This is to reduce the dimensionality of the dataset and to see if amplified and not amplified can be clearly separated.

### Heat-Map HER2 Amplification vs Top Associated Gene
A simple heat-map which compared the correlation between HER2 amplification and the top associated genes. 

### LASSO Regularised Cox Regression
The regression is built with the goal of trying to predict the probability of a patient’s survival.
The first step is to determine whether a patient has survived and how long they have had the diagnosis.
Then, to match the IDs. 
With this information, an overall survival model can be created using a LASSO Cox cross-validation model can be set.
For LASSO, set alpha to 1 and family to cox.
This is to find the lambda for the prediction model.
Then, using this lambda LASSO, a prediction model can be fitted.
To adjust the model to a ridge, simply change the alpha to 0, or elastic net, have it between 0-1
If LASSO selects no variables, try using ridge, and it does not perform variable selection.
At the end, using one of the models, a risk score can be calculated and then a Kaplan-Meier to examine a patient's overall risk score.

