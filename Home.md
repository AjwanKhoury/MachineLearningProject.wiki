# **Feature Engineering** 
### in order to understand better the data i will add new features: 
* totalSpend: total amount spend in each transaction (quantity*piece price)
* totalTransaction: the total amount of transaction by customer
* diff: the time between purchase \
adding new feature are very important for segmentation if my goal is to target better my customers

### PREPARATION
some preparations needed in order to create correct and accurate features
* change dtype for feature (dateTime)
* reorder the feature by the date and customer so when we apply the diff() we get the result in correct order
* we will compute the max date so we get the last purchase date

***

# SCALING
* before moving forward on the process, since we having different range of number we want to scale the data, but why ?
* 2 reasons:1st if we want to compare we have to give them a common scale . 2nd but very important, kmeans use distance metrics in order to compute the cluster so if we dont want to get an incorrect result due to incorrect value we want to rescal the value then to feed the algo with the new values
* we will not scale the customerId since its not needed
* after we scale the data we will get an array of values so we will create a new df from the result in order to work with

