# Welcome to the CATSR-Flight-Prediction-BTS wiki!

**Team ATASH:** Alexander Aguilar, Tan Yiyou, Amber Jabeen, Sohrab Mamdoohi, Hossein Fotouhi

_Original data set for project:_ Bureau of Transportation Statistics

_Link to data set:_ https://www.bts.gov/topics/airlines-and-airports-0  

**Abstract**
The National Airspace System (NAS) accommodates over 30 thousand flights per day.
Each aircraft performs between 4 and 12 flights per day. The aircraft accumulate arrival
delays as the day progresses due to waiting for other flights to depart from arrival gates,
waiting for passengers and crew from connecting flights, waiting for aircraft services that
are delayed servicing other flights, and a myriad of other factors related to departure
and arrival slot availability. Dispatchers in Airline Operation Centers (AOC), and air
traffic managers at the Air Traffic Control Command Center (ATCC), monitor the status
of the cumulative flight arrival delays in the NAS. When arrival delays are anticipated,
AOC/ATCC takes actions to mitigate the effects including cancelling flights, reprioritizing
flights, and delaying departures. Their ability to manage the arrival flight delays is
predicated by an accurate forecast at Noon of the cumulative arrival delays throughout
the rest of the day.
This project analyzed the daily cumulative arrival flight delay data in the NAS for two
years and evaluated four alternative methods for predicting cumulative arrival flight
delay data for the rest of the day starting at Noon. The cumulative NAS arrival flight
delays for 2018/2019 has mean = 293.81 (10 3 minutes), median = 270.13, and standard
deviation of 120.42. A cluster analysis identified three groups of cumulative NAS arrival
flight delays: Normal (&lt; 337.88), Semi-Normal (337.88 to 543.55), Abnormal (&gt; 543.55).
A Recursive Linear Regression method forecasting hourly cumulative delays performed
with RMSE = 28.5 e03. Classification methods Support Vector Machine (SVM), Random
Forest (RF), and Long Short-Term Memory neural networks (LSTM) method yielded
accuracy of 0.772. 0.734, and 0.780, respectively. The details of the methods and
limitations of each method are described in the report.


# CATSR-Flight-Prediction-BTS

Orignal Source of the Data:

https://www.transtats.bts.gov/Fields.asp

These datasets should be downloaded first.
This will allow you to be able to run the scripts.
Datasets used for Scripts:
final_data.csv
Airlines.csv
Airport.csv
EQ.csv
Processed_Data.csv
cancellations_dep.csv

https://exchangelabsgmu-my.sharepoint.com/personal/hfotouhi_masonlive_gmu_edu/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fhfotouhi%5Fmasonlive%5Fgmu%5Fedu%2FDocuments%2FLarge%20Datasets&originalPath=aHR0cHM6Ly9leGNoYW5nZWxhYnNnbXUtbXkuc2hhcmVwb2ludC5jb20vOmY6L2cvcGVyc29uYWwvaGZvdG91aGlfbWFzb25saXZlX2dtdV9lZHUvRXZLakFVX0NVTVZPcnZpYkxuZTVtWFVCQXZMZ09DUDZidHVjSUlLRW5TTHVqZz9ydGltZT1VUGpoVVNmOTEwZw


This link contains rest of the large files (unable to upload to GitHub):
act_arr.csv
act_dep.csv
data.csv
data_cleaned.csv
Datasets 690.zip


Programs needed to run scripts: R/Rstudio and Python
****The order of code scripts: ****

00 Merge Data.py
01 Clean Data.py
02 Visualize Cleaned Data.py
03 Data_Prepared_for_Modeling.R
04 Plots.R
05 Mapping.R
06 LSTM Time Series.py
07 ATASH(SVM,NN,RF).R
08 Kmean Clustering.py
09 LSTM Time Series (Categorical).py

****Descriptions of each: ****

Need to merge and clean the dataset:
Merging the datasets may require extensive computing power so Argo was used

00 Merge Data.py *This code shows how the data set was merged using python.

The dataset was cleaned to remove the outliers and unwanted attributes.

01 Clean Data new.py
This code shows how the data was cleaned and prepared for analysis using python.

Data Exploration with R/Rstuido:

Mapping.R
This code was used for the data mapping done in R.

Plots.R
This code is for the plots that were created in R as part of the analysis.

Preparation for modeling:

Data_Prepared_for_Modeling.R
This code is for the data that was prepared for analysis in R.

Modeling Code:

ATASH(SVM, NN, RF).R
This is the code for the SVM, NN, RF analysis methods in R.

Data Exploration with Python:

02 Visualize Cleaned Data.py
This code was used for creating visualizations to see cleaned data using python.

Modeling with Python:

06 Time Series with weekday arr dep delays.py
This code was used to do a time series analysis looking the arrival and departure delays using python.

07 Kmean Clustering.py
This code was used to perform Kmeans clustering analysis using python.

08 Time Series with weekday arr dep delays (Categorical).py
This code was used to conduct time series analysis with weekday arrival and departure delays with addition of Categorical analysis using python.

Also, attached to this project will be a pdf file called atash.pdf that will contain the report. Following the report can also help to recreate the project.

Feel free to see how other models such as linear regression, logistic regression, and decision trees can be applied to the flight delays to make a prediction of delay outlook for the given day.  Of course, there can be different parameters that can be applied to these models that can potentially help to provide better accuracy.  As well as the addition of potentially other important variables that can help to determine the flight delay such as weather, maintenance, cargo, and bird strike.
