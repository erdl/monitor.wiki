# Purpose

This Tableau workbook can be used to check for outliers in the database.

The dhhl database's workbook can be found **[here]** (currently in progress)
The frog_uhm databse's workbook can be found **[here]** (currently in progress)

## How to use the graph
Once downloaded, load the workbook in Tableau and click on the "Outlier Monitor" Dashboard tab:

![identifying outliers](https://user-images.githubusercontent.com/30536250/35251132-e54b28e0-ff7d-11e7-8ecc-4ced38a659c6.png)

Use this Dashboard to see if the outliers look normal or if they should be removed from the database. You can select which house/building to look at data for by selecting a Building Id from the options on the right.

## Using this file for other databases

If you need a workbook like this one for another database you will need to create one: 
 1. Create a new workbook and connect to a PostgreSQL. 
 1. Type the database name, your username, and password in. 
**(insert image here)**

 1. Select the sensor_info or purpose table (whichever table gives you all the information about each sensor), and inner-join it with the reading table.
**(insert image here)**

 1. Create a box-and-whisker plot with the Purpose Id dimension in the Columns box, and the value or reading measure in the Rows box.
**(insert image here)**

 1. Disaggregate the measures by unchecking the box in the drop-down list seen below.
**(insert image here)**

 1. Drag the Type dimension (or whichever dimension gives you the type of unit being measured) to the Color Mark.
**(insert image here)**

 1. Decide which types you want to group in a single graph, and create graphs to include all of the types. (It may be time-consuming to wait for the request to be processed for all of these, so it may be worthwhile to create an extract before doing this step)
**(insert image here)**