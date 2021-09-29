## Abstract:

The Metropolitan Transportation Authority is the largest transportation network in North America. The MTA network consists of the nation's largest bus fleet and more subway and commuter rail vehicles than all other United States.
Despite that, transport companies were affected by the Corona epidemic economically
So, providing officials and taxi owners with data on crowded stations, locations and peak times so that they can increase the number of cars or raise prices in those areas and increase their income.

## Question/need:
•	What is the framing question of your analysis, or the purpose of the model/system you plan to build?
Providing taxi companies with places and times for crowded stations to raise and estimate delivery prices or to increase the number of cars in crowded stations.

•	Who benefits from exploring this question or building this model/system?
Taxi owners will benefit from this system by estimating delivery prices according to peak times or increasing the number of cars in crowded places.

## Data Description:
•	What dataset(s) do you plan to use, and how will you obtain the data?
The New York MTA publishes weekly turnstile data on its developer page. data is a series of data files containing a cumulative number of entries and exits by station, turnstile, date, and time. Data files are produced weekly, data records are collected typically every 4 hours with some exceptions.

The dataset is content on 11 columns are:
C/A,UNIT,SCP,STATION,LINENAME,DIVISION,DATE,TIME,DESC,ENTRIES,EXITS .

•	What is an individual sample/unit of analysis in this project? What characteristics/features do you expect to work with?
We will deal with the data of the time of entry and exit of the station and the name of the station.

•	If modeling, what will you predict as your target?
* After providing the taxi owners with the data, it is possible to increase the number of cars in those specified places and times.
* Raising the income of those responsible for taxis when raising the prices of delivery to those crowded stations.


## Tools:
•	How do you intend to meet the tools requirement of the project?
using SQL and python, jupyter and use Python libraries: pandas, numpy, matplotlib.pyplot and seaborn.

•	Are you planning in advance to need or use additional tools beyond those required?  
At the moment there are no additions.
