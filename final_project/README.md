**Question** 
My question is this: Is higher income correlated with a higher spending score in the "Mall Customer Segmentation Data" dataset from Kaggle? 

**Data Source and License**
The link to access the dataset is here: https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python The license type is "Other" and is actually a fictional dataset from "Udemy's Machine Learning A-Z course." 

**Findings**
I first split the income and spending score data between train and test data (0.7:0.3),and then I ran a linear regression and computed R^2. R^2 was negative (~ -0.046), which means that this model performed badly at predicting unseen values. I also calculated r (r = ~0.0099), which is a negligible positive correlation. I did not find a high correlation between income and spending score, but still noticed around 5 distinct groups in the scatterplot, so I pivoted to asking whether age is correlated with a higher spending score. I ran a linear regression and computed R^2 between age and spending score. R^2 was ~0.138, which indicates that this model weakly explains 13.8% of the variance in spending score. I also calculated r to be around -0.3272, which shows a moderate to weak correlation. I then made bar plots of spending score by age divided into age brackets, and found that customers under 35 had noticeably higher spending scores than customers older than 35. I made one bar plot for the mean and one for the median, and both showed this trend. This could indicate that the mall is successful at catering to younger customers, but could also indicate that the mall needs to try cater more to older customers.

**Limitations** 
Some things to keep in mind is that this dataset is relatively small, containing only 200 customers. Also, r was calculated using all 200 values whereas R^2 was calculated using only 60 test values. Additionally, simple linear regression only captures straight-line linear trends, which could overlook clustering or other trends. Finally, Spending Score (1-100) is "Score assigned by the mall based on customer behavior and spending nature" and is hard to quantify properly. It is important to remember that correlation does not mean causation, and age is only part of the picture and does not fully explain individual behavior.

**How to Run**
Download the file "final-project.ipynb", then download the dataset "Mall_Customers.csv". Put both of them into a Jupyter notebook folder together, open the "final-project.ipynb" and you should be able to run it.

**Cleaning Log:**
I used df.isna().sum() to check for missing values. There were none.
I also used df.shape to see how many rows and columns there were, and there were 200 rows and 5 columns. 
I checked for duplicates using print(df.duplicated().sum()) and there were none.
Lastly, I checked for data types. There were int64 and string, which makes sense.

I did not remove or impute any values, and I did not alter the dataset.

**AI Prompt Log:**
I copied the code for splitting the data from module 7 lab 1, and the line "len(X_train), len(X_test), len(y_train), len(y_test)" was given to me by google gemini.

For the scatterplots and linear regression charts, I copied the code for graphing the fitted regression line from module 7 lab 1, which was from google gemini. Gemini also told me to differentiate between X_test and Y_test by adding _age or _income (Ex: X_age_test).

I asked google gemini "how do I write the code to get r" and it gave me the code "df["Annual Income (k$)"].corr(df["Spending Score (1-100)"])"

I asked google gemini "make me a bar plot that segments spending scores in age brackets" and I used the code it gave me. 

I asked google gemini "make me a bar plot showing the median spending score that segments spending scores in age brackets" and I used the code it gave me.
