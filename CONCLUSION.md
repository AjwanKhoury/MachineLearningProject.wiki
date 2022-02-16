# **Conclusion**
* i looked at the data from different perspective
* first we found few feature that needed some preparations like normalization, droping missing data etc
* we group the data by customer and not as individual since we the goal is customer segmentation
* TIMEWISE : we have observed that arround october there is a peak probably due to some special days/ holidays
* OUTLIERS : we use a method to find the outlier after we scalled them so the value dont affect the algo and put them under 'outlier' if no need - then we drop all the indices that were found as outlier
* ALGO : i use diff method such as gmm , silhouette , elbow in order to found the best number of cluster, i also explain why each algo is better and i found that gmm give us the best score also we can observe it in the plots
* finally after ploting each feature based on the cluster we found that some cluster has higher value than other which gave importance how we choose the number of cluster . for example cluster one have much higher value in the number of diff days than other cluster, also total invoices having also higher value in cluster 0 than other

**\**to conclude i found that project very interessting, using many differents methods (like timeseries) and other that i didnt know before, of course lot of job can be added in order to get much better understanding, thanks to many hours of reading towarddatascience /medium , youtube i understand more the idea of clustering- hope you enjoy as much as i did by doing the project****