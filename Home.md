Welcome to the MachineLearningProject wiki! /n
**Feature Engineering**
in order to understand better the data i will add new features
totalSpend: total amount spend in each transaction (quantity*piece price)
totalTransaction: the total amount of transaction by customer
diff: the time between purchase
adding new feature are very important for segmentation if my goal is to target better my customers

# PREPARATION
some preparations needed in order to create correct and accurate features
> > > change dtype for feature (dateTime)
> > > reorder the feature by the date and customer so when we apply the diff() we get the result in correct order
> > > we will compute the max date so we get the last purchase date

***

##SCALING
before moving forward on the process, since we having different range of number we want to scale the data, but why ?
2 reasons:1st if we want to compare we have to give them a common scale . 2nd but very important, kmeans use distance metrics in order to compute the cluster so if we dont want to get an incorrect result due to incorrect value we want to rescal the value then to feed the algo with the new values
we will not scale the customerId since its not needed
after we scale the data we will get an array of values so we will create a new df from the result in order to work with

***

CONCLUSION !!
i looked at the data from different perspective
first we found few feature that needed some preparations like normalization, droping missing data etc
we group the data by customer and not as individual since we the goal is customer segmentation
TIMEWISE : we have observed that arround october there is a peak probably due to some special days/ holidays
OUTLIERS : we use a method to find the outlier after we scalled them so the value dont affect the algo and put them under 'outlier' if no need - then we drop all the indices that were found as outlier
ALGO : i use diff method such as gmm , silhouette , elbow in order to found the best number of cluster, i also explain why each algo is better and i found that gmm give us the best score also we can observe it in the plots
finally after ploting each feature based on the cluster we found that some cluster has higher value than other which gave importance how we choose the number of cluster . for example cluster one have much higher value in the number of diff days than other cluster, also total invoices having also higher value in cluster 0 than other
