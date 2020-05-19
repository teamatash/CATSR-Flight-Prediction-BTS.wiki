Welcome to the CATSR-Flight-Prediction-BTS wiki!

Team ATASH: Alexander Aguilar, Tan Yiyou, Amber Jabeen, Sohrab Mamdoohi, Hossein Fotouhi

Original data set for project: Bureau of Transportation Statistics
Link to data set: https://www.bts.gov/topics/airlines-and-airports-0  

Abstract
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