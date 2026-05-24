# MCEN 3030 Machine Learning Project #
Amelie Dumont


## Deliverable 1 ##

I selected to go with the Dry Bean Identification for this project.

&nbsp;

The initial prompt I used was:

    I am trying to do a machine learning project where the goal is to predict the type of bean through geometric measurements.
    I have a spread sheet with columns 'Area', 'Perimeter', 'MajorAxisLength', 'MinorAxisLength', 'AspectRation', 'Eccentricity',
    'ConvexArea', 'EquivDiameter', 'Extent', 'Solidity', 'roundness', 'Compactness', 'ShapeFactor1', 'ShapeFactor2', 'ShapeFactor3',
    and 'ShapeFactor4'. There are approximately 13600 rows. I will ask for MATLAB code soon,
    but first: let's discuss the best way to model this data set


In my follow up prompt, I included the classifications for the bean types given I forgot to include them initially. These bean varieties were: 
    
- Seker
- Barbuyna
- Bombay
- Cali
- Horoz
- Sira
- Dermason



Per the recommendation for this particular data set, I asked the LLM for a Correlation Heatmap code which once in MATLAB produced the following image:

![Correlation Heatmap of Bean Geometric Features](Correlation_Heatmap_Png-1.png)


The parts that were going to be most helpful are those with higher correlation coefficient. The closer a correlation is to 1 (or -1), the stronger the linear relationship is between the two variables. 1 would signify a positive, linear relationship between the two variables. Meanwhile, -1 signifies a negative, linear relationship between the two variables. This gets a little more complicated at or around 0 given that it could either mean there is no relationship between the two variables, or they actually have a non-linear relationship.


I also did an R-squared matrix to better understand the Correlation Heatmap. R-squared is called the "coefficient of determination". This is the format I am more accustomed to seeing regarding correlation thanks to my previous statistics class.

![R-squared (Coefficient of Determination) Matrix](R_Squared_Matrix.png)


While not necessary to have, seeing it in number form is a lot easier for me to comprehend. It gives me a good idea of which combination of two variables I can expect to be the best match to predict the bean type. The closer to 1, the better the model predicts the outcome, or bean type in this case. At 0 the model does not predict the outcome and at 1 it does predict it perfectly. In this case we will ignore the diagonal of 1's given that they are the R-squared value with the two variables being the same. So area and area, perimeter and perimeter, and so on.

With this, I felt comfortable and confident enough to proceed to the next deliverable.

&nbsp;


## Deliverable 2 ##


Random Forest was suggested given that there were over 13,600 rows of data. The advantage of this was it allowed me to be able to average the results of clusters of trees. This cluster would be in the hundreds in terms of tree count. Had I gone through each tree individually, there is an increased risk for noise in the data and will also be time inefficient. We want the smallest Big O time complexity as possible. Random Forest is the perfect balance. It also allows us to input data that may not have linear relationships. Eccentricity and Solidity were given as one such example with a large difference between the types of beans. It was also noted that with some training, MATLAB would be able to produce a "Predictor Importance" chart that will help determine what variable would better distinguish between the bean types.

&nbsp;

## Deliverable 3 ##


![Bean Classification Confusion Matrix](Random_Forrest_Iteration_1_Png.png)

Above is the result of my first iteration of my confusion matrix for my bean classification. The blank cells are all equivalent to 0 or 0%. The blue cells represent the correct classification along with the number of beans that were correctly classified. It is a diagonal line given that is where the two instances of each bean type's name meet. The light red cells represent the incorrect classifications.

Both below and to the right of the matrix are two cells per bean type per section that list the percentage of correct classifications and the percentage of inaccurate classifications. This matrix has an accuracy of 92.25% per calculations made in the code. We also see that Sira had the largest errors while Bombay had no errors. Dermason was second for most errors as well but is slightly more reasonable than Sira.


&nbsp;

## Deliverable 4 ##

![alt text](Random_Forest_Iteration_2_Confusion_Matrix_Png-3.png)


The Minimum leaf size was 1 previously but it was upped to 5. The number of trees in a cluster was also increased. It went from 100 originally to 200. Using OOB I was able to determine that eliminating area, minor axis length, and solidity would increase my accuracy. This was correct as it increased to 97.28%.


&nbsp;

## Deliverable 5 ##

![alt text](featureImportantce-1.png)

This is my feature importance plot with the area, minor axis length, and solidity all removed. In the future, removing eccentricity and shape factor 3 could maybe increase the accuracy.

&nbsp;

## Citation + Data Set ##

The Dry Bean dataset was taken from UC Irvine Machine Learning Repository. The citation and link to the data set is listed below:

Dry Bean [Dataset]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C50S4B.

