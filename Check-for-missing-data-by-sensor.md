# Purpose

These Tableau workbooks can be used to check each Purposeid in the DHHL database for any missing data at a quick glance. The workbooks are separated by sensors that with different data collection time periods (e.g. 4 data points an hour, or 60 data points an hour). 

The workbook can be found [here](**in progress**).

## How to use the graph
Once downloaded, load the workbook in Tableau and check to see if there are any dips in the graph. This graph will show all of your data points across a timeseries.

We normally program Egauge sensors to take readings every minute (so we expect 60 counts every hour). As you can see from this image there are certain points where the count goes below 60. This means that we have missing data for those houses at those times:
![persensor_overview](https://user-images.githubusercontent.com/30536250/37009225-1ec4db66-208a-11e8-85b2-33abd263e99f.png)

Click on the next 8 sheets to see the each individual house showing counts for each purposeid within the houses:
![persensor_houses_egauge](https://user-images.githubusercontent.com/30536250/37010107-0076f456-208e-11e8-9d64-065945bd9a31.png)

For Hobo sensors, we normally program them to take data points every 15 minutes (4 counts every hour): 
![persensor_overview_hobo](https://user-images.githubusercontent.com/30536250/37009310-6e441d82-208a-11e8-8a80-f698b1022c89.png)

Click on the next 8 sheets to see the each individual houses showing counts for each purposeid within the houses:
![persensor_houses_hobo](https://user-images.githubusercontent.com/30536250/37010110-02f9246a-208e-11e8-9289-f358e0f64d1a.png)



**Note**: If you have data that isn't automatically uploaded to the database - such as Hobo data - you may just have data that didn't get uploaded yet, not necessarily missing data. 