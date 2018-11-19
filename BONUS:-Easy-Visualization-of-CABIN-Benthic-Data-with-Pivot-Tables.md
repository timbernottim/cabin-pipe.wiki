_Note: This WIKI page is primarily for those who do not have a good grasp on R visualization tools such as ggplot2 for representing the benthic data files._

An easy way to get to know your benthic macroinvertebrate community for each site is to visualize the percent composition of the site. This visualization tool allows you to gauge the relative proportional representation of certain taxa of macroinvertebrate within your site. These figures can be a hassle to configure however, Excel's pivot table function makes this super easy. 

Open up any matched or raw benthic file you are interested in. Select the entire data set and press insert > PivotTable and click OK. A sidebar should pull up pictured below. Drag the "Site" and "Year" values into the row tab and the "Family" value into the columns tab. Drag the "Values" tab into the Values tab. Your PivotTable fields tab should look like the one depicted below. 

![](https://github.com/timbernottim/images/blob/master/picot_table_tools.JPG)

Next, under the values tab, click the drop-down arrow on the Sum of Count bar and select "Value Field Settings". Navigate to the second tab entitled "Show Values As" and select "% of Row total" under the drop-down menu (this essentially gives you the percent composition of each individual taxa for a given site-year combination). 

![](https://github.com/timbernottim/images/blob/master/value_field_settings.JPG)

To ease the navigation of the pivot table, insert two Slicers under the PivotTable tools tab, one for the Site value and one for the year value. Next, insert a stacked bar plot under Insert > Insert Column or bar chart (top left under chart type pictures) > Stacked column. Now, you can select the sites and years of your choice using the slicers you created and they will be visualized automatically with the stacked bar plot. An example file for the above instructions may be found in the code section of the github page entitled `benthic_matched_mda01_data_PivotTable_visualization_example.xlsx`

_Note: The annoying grey buttons on the chart can be removed by de-selecting the Field Buttons tab under the PivotChart Tools header_

_Note: In order for the chart to only show 100% on the Y axis, you have to go under the vertical axis tools for the chart and set the Y max=1_

![](https://github.com/timbernottim/images/blob/master/final_product.JPG)