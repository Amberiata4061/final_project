Process Book - final project - Amber van Tuijl

TEMPLATE:
- What I've worked on:
- What problems I encountered:
- What I learned:
- Which resources did I use:
------------------------------------------------------------------

24-11-26 
- What I've worked on:
	Loaded the gene expression dataset using pandas in Zedd. 
	Looked at the structure and dimensions of the dataset
	Checking for missing values, duplicated values and data types 
	Looked at the descriptive statistics of the gene expression values

- What problems I encountered:
	The dataset is quite big. It contains more that 20,000 genes, so I first had
	to understand how the data is organized. I was also not completely sure which quality
	were necessary. 
	I have to change the structure of the dataset (for PCA), if I want to combine the gene 	expression dataset with the clinical dataset. 

- What I learned:
	In the gene expression dataset: no missing values or duplicated. The dataset is really 	clean. For the clinical dataset, I have to start selecting columns of interest. 

- Which resources did I use:
	UCSC Xena - for the datasets and also the dataset description. 
	Old Pandas Jupyter Notebooks
------------------------------------------------------------------

27-11-26
- What I've worked on:
	Trying to understand how I can easily use Jupyter Notebook myself - in a clear way. 
	Added introduction and research question. 
	Organized the code that I had written previously (in Zedd) in Jupyter

- What problems I encountered:
	I am not sure how detailed the explanations in my notebook should be. Do I first 
	pretend it's a diary and then reel in the unnecessary comments near the end?
	I'm also having a little trouble with organizing the work that needs to be done for 
	the two different datasets. Normally I would write different functions and make very 	
	clear division in Zedd, but I still need to find out how to give it structure in 	Jupyter. 

- What I learned:
	Decided to follow a 1.1.1 --> 1.1.2 --> 1.1.3 structure in Jupyter now. I saw this on 	
	google. I also found out how to use different levels of headings to organize my 	notebook. 
	
- Which resources did I use:
	Google search bar
	Scientific Programming Website  
------------------------------------------------------------------

01-12-26 

- What I've worked on:
	Loaded the clinical dataset 
	Checked the dimensions and duplicated + missing values 
	Selected the columns relevant to my research question 
	Checked for missing values in the selected columns. 

- What problems I encountered:
	There are quite a few missing values in the clinical dataset (more than 20%). I wasn't
	sure what to do with them. The missing values are in the molecular subtype column. 
	Missing subtype information does not necessarily mean that these samples belong to 
	an unknown subtype. It could also mean that they were not properly classified. 

	For now I decided to keep these samples in the dataset. I will first focus on the 
	samples with a known subtype and if there is enough time, I'll look further 
	into the samples without a known subtype. Maybe these samples show similar gene 
	expression patterns as the known subtypes. 

- What I learned:
	Molecular subtypes are not equally distributed in the dataset. Something to keep in my
	mind when interpreting my clustering results later on. 
	
- Which resources did I use:
	UCSC Xena website

------------------------------------------------------------------

02-12-26
- What I've worked on:
	Changed the structure of the gene expression dataset by transposing the dataframe
	Combined gene expression dataset with the clinical dataset
	Preprocessed the combined dataset 
	
- What problems I encountered:
	I had to combine two datasets that do not contain exactly the same samples. I found 
	the .intersection() function for this. 

	I also noticed that the sample_type and molecular subtype are not the same. Some
	primary tumor samples are classified as the Normal-like molecular subtype. So I had to 
	make sure I did not accidentally remove these. 

	I was (and still am) also not completely sure which preprocessing steps were necessary
	before performing PCA. Should I remove genes with low or zero variance? Should I 	select the most variable gene? And do I need to standardize the data if its already
	normalized and log2-transformed?

	For now, I decided to perform my first PCA using all genes without additional 
	standardization or feature selection. This will give me a baseline that I can use to
	compare my results with later analysis.

- What I learned:
	How to transpose and combine two datasets
	how to separate the variables used for PCA from the clinical information 
	Feature selection and standardization are not necessarily required before 
	performing PCA, but these decisions can influence the results, so I have to come 
	back to this later. 

- Which resources did I use:
	UCSC Xena website
	Old Pandas Jupyter Notebooks
	Pandas documentation: DataFrane.transpose(), Index.intersection(), DataFrame.join()
	DataFrame.drop()


------------------------------------------------------------------

03-12-26

- What I've worked on:
	Installed scikit-learn in Jupyter Notebook 
	Performed first PCA using 10 principal components 
	Looked into what the principal components actually represent 
	Calculated the explained variance of the first 10 principal components 
	Looked into literature about selecting the number of principal components
	Performed PCA with 100 and 50 principal components 
	Created two Scree plots

- What problems I encountered:
	The biggest challenge was understanding what PCA actually does to my dataset. 
	I have some difficulty with deciding on how many principal components I should use. 
	I started with 10 components to test whether I could successfully perform a PCA. 	However, there was no specific reason to only select 10. 

	The first 10 principal components together explain approximately 38,5% of the 
	total variance. I was not sure whether this was enough for my research question or 
	whether I should aim for a higher percentage. 

	I also find it difficult to understand whether there is a specific percentage of 
	explained variance that is considered sufficient. I looked into literature and decided
	to use 70% (for now) cumulative explained variance as an initial target. 

	To investigate further, I created a scree plot with 50 and 100 components, to see if
	I could identify an 'elbow point'. Because of this, I could see clearly that the 
	curve flattened somewhere between PC10 and PC20. This is something to keep in mind. 

	Something else to keep in mind is that a PC that explains a large percentage of the 
	total variance does not necessarily contain the most biological information. A 		component with a relatively lower explained variance might still be important for 
	distinguising breast cancer subtypes. 

	Lastly, I came across the random_state parameter. I do not yet fully understand this 
	parameter and decided to leave it out for now. However, I do want to look into 
	reproducibility before performing the final analysis. 

- What I learned:
	The difference between .fit() and .fit_transform()
	How to calculate the explained variance of each principal component
	How to create Scree plot
	How to look into selecting the correct number of principal components for further 
	analysis. 
	There is no universal percentage of explained variance that is optimal for every PCA

- Which resources did I use:
	Scikit-learn documentation - Installing scikit-learn, Principal Component 		Analysis(PCA)
	Jolliffe & Cadima (2016) -- Principal components analysis: review and developments. 
	Principal component analysis based methods in bioinformatics studies (2011)


------------------------------------------------------------------

04-12-26


- What I've worked on:
	Calculating cumulative explained variance of first 100 components
	Cumulative explained variance plot
	Performed PCA with 150 components 
	Created PCA scatter plot without subtype labels and with the known subtype labels 
	Compared different combinations of the first three principal components 

- What problems I encountered:
	The first 100 principal components explain only 67.61% of the total variance. I want 
	to reach approx 70%, so I increased the number to 150.
	I am still unsure if 150 components is the best choice for my research question, but 
	this is a question for later. 
	The PCA scatter plots show a huge overlap between the subtypes. I tried different 
	combinations of the first three components to see if I could see any better 
	separation.

- What I learned:
	How to calculate cumulative explained variance (with cumsum())
	Difference between scree plot and cumulative explained variance. 
	.transform() function 
	PCA scatter plot only shows a small part of the total variation in my dataset

- Which resources did I use:
	Scikit-learn documentation: Principal Component Analysis
	NumPy documentation: cumsum()
	Pandas documentation 
	Matplotlib documentation: scatter plots



------------------------------------------------------------------

05-12-26 


- What I've worked on:
	Created a three-dimensional PCA scatter plot using PC1, PC2 and PC3
	Tried to make the matplotlib scatter plot interactive with Plotly 
	Tried to interpret the initial PCA analysis 
	Looked into the basic principles of K-means clustering

- What problems I encountered:
	I wanted my 3D plot to be interactive, had to go back and figure that out. 
	Although the 3D scatter plot improved the visual seperation of the subtypes. There
	is still al lot of overlap between the subtypes. I decided to look further into 
	K-means clustering, but this is completely new to me. I need to understand how the 
	algorithms work before starting the analysis. I have difficulty imagining how samples 
	can be grouped based on 150 dimensions. 

- What I learned:
	How to create a three-dimensional scatter plot with Matplotlib 
	How to create the interactive 3D scatter plot 
	How to use Plotly 
	Difference between PCA and clustering
	How K-means clustering works (basic principles)

- Which resources did I use:
	Matplotlib documentation: 3D scatter plots 
	Polly documentation: 3D scatter plots - styling markers
	Scikit-learn documentation: K-means clustering 


------------------------------------------------------------------

06-12-26


- What I've worked on:
	Looked into methods for selecting the number of clusters 
	Looked into the elbow method and the meaning of inertia 
	Performed K-means clustering with 1 cluster and 2 clusters to compare inertia 
	Performed K-means clustering with 10 clusters 
	Created an elbow plot. 

- What problems I encountered:
	I am still unsure how many clusters I need to select. I don't want to automatically 
	select five cluster because I know there is 5 different subtypes in my data.
	I found it a little bit difficult to understand what inertia is. My first value was
	around 15 million - didn't know if this was a good or a bad thing. 
	The elbow plot that I made does not show a clear elbow point. The curve starts to 
	flatten around three of four clusters, but I am still unsure which number to select. 
	So, I need to find an extra method to make that final decision. 

- What I learned:
	How to import KMeans function from Scikit-learn 
	How to select the numbers of clusters
	How to fit a K-means model to my PCA results

- Which resources did I use:
	Scikit-learn documentation: K-means, Clustering 
 