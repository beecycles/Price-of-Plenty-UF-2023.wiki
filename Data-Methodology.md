## **Data methodology on where the data came from, what was done to it before the code picks up and how visualizations were completed for the following stories**

 * [In the Shadow of Phosphate: A Data Story on Life Near Industry in Florida, by Katie Delk](https://projects.wuft.org/priceofplenty/justice/in-the-shadow-of-phosphate-a-data-story-on-life-near-industry-in-florida/)
 * [Fertlizer Flatline?, by Abigail Hasebroock](https://projects.wuft.org/priceofplenty/futures/fertilizer-flatline/)
 * [When the Storm Hits, by Alan Halaly](https://projects.wuft.org/priceofplenty/justice/when-the-storm-hits/)

***
***

### _**From Katie Delk (UF student), who took a data-intensive look at injustices of where phosphorus sites in Florida are located and made a series of visualizations (story here: (https://projects.wuft.org/priceofplenty/justice/in-the-shadow-of-phosphate-a-data-story-on-life-near-industry-in-florida/)):**_

#  In the Shadow of Phosphate: A Data Story on Life near Industry in Florida

## Purpose of the Project

Florida is home to a majority of the nation’s phosphate mining for fertilizer production. Past analyses have found that [communities of color](https://psci.princeton.edu/tips/2020/8/15/racial-disparities-and-climate-change) and lower-income areas are often disproportionately affected by environmental hazards like pollution. This issue is complex and measurable in racial patterns, income level, education access and health status near mining facilities. 

News coverage has highlighted Black communities in Louisiana’s Cancer Alley that fight back against disproportionate impact of pollution from industry in their neighborhoods, but has only alluded to Florida counties with high poverty rates such as DeSoto fighting back against mines.

I compiled a series of data visualizations that show the poverty rates and median income of census tracts and ZIP codes surrounding Florida phosphorus mines, plants and gypsum stacks. I also analyzed racial data and found that communities near phosphate sites are still majority white. Together, these analyses serve to identify the communities most impacted by these sites. The following is the data methodology behind these analyses.

## Assembling the initial list of sites

First, I assembled all 25 phosphogypsum stack sites in Florida from the [Florida Department of Environmental Protection](https://geodata.dep.state.fl.us/maps/florida-gypsumstacks) Geospatial Open Data page on Florida Gypsumstacks. The data was updated on Feb. 20, 2023 and indicates that four of the 25 are still active. I added ZIP codes to three of the addresses that didn’t have them and converted each individually to coordinates. Then, I made sure the addresses and coordinates were correct on Google Maps.

With data from the [U. S. Geological Survey](https://mrdata.usgs.gov/mrds/find-mrds-graded.php)’s Mineral Resources Data System, I recorded the location of 202 phosphorus sites in Florida. The database had 349 rows. Cleaning the data required removing duplicate rows that didn’t include the site name and location information. I sifted through the set, first by filtering for “plant.” The cleaned dataset shows 42 phosphorus plants in Florida. I then converted the coordinates to addresses, using [Geocodio](https://www.geocod.io/). I also manually added the cities and ZIP codes. I verified each plant coordinate and address by ensuring the two aligned on Google Maps.

For the mines, I downloaded the 235 rows of data containing names, counties and states of phosphorus mines across the country from the [U.S. Geological Survey](https://mrdata.usgs.gov/mrds/find-mrds-graded.php) Mineral Resources Data System. I removed repetitions of years and sites, which shortened the list to 24 in the United States, then 11 in Florida. I then manually searched each address and coordinates for the sites. Many of the sites are duplicated because they span multiple counties, such as South Fort Meade Mine, which is in Hardee and Polk counties. I used the entrance addresses in these instances and listed them once. 

In a separate spreadsheet, I combined the 78 phosphate sites in Florida I collected and sorted them by owner, facility, county, state, address, city, ZIP code, latitude, longitude, site type and status (for gypstacks only).

## Justification for combining three site types

According to Lance Kautz with the FDEP’s Mining and Mitigation Program, mines are located near plants for the transportation of phosphorus and other byproducts. Both plants and mines require maintaining dam integrity for the clay settling areas and surface water quality. All three types of sites can impact groundwater, Kautz said.

“Human health is directly tied to environmental health,” Kautz said in an interview for this project. “Having good quality groundwater and good quality surface water has a net benefit to the human health of the surrounding area.”

Because of the close proximity between sites and similar regulation standards, I chose to study them together in my data analysis. A community close to mining is also likely close to plants and gypsum stacks.

## Poverty analysis

My first question for analysis was: Are phosphate operations in Florida most likely to be located in areas with higher poverty rates? The trend suggests that they are.

I used Quantum Geographic Information System (QGIS), a free, open-source software, to analyze poverty levels overlaid with the 78 Florida phosphate sites in U.S. Census tracts and ZIP codes. I analyzed census tracts and ZIP codes independently of each other. Plotting the locations of the sites reveals that they are concentrated in an area of Central Florida known as Bone Valley, with 18 in the city of Mulberry, census tract 148.02, according to the QGIS analysis with census tracts, and some in North Florida. 

I downloaded the Table B17026: Ratio of Income to Poverty Level of Families by census tract and ZIP codes as a Shapefile from [Census Reporter](https://censusreporter.org/data/table/?table=B17026&geo_ids=04000US12,140%7C04000US12,860%7C04000US12&primary_geo_id=04000US12). The below-poverty state average is 9.36%. After importing both the coordinates of the sites and the poverty shapefiles into QGIS, I edited the properties of the poverty shapefile by removing all columns at the poverty line and above, created a column for the total below the poverty line and the percentage of the total below the poverty line per tract and ZIP code (TotPov / Total * 100). Then, under the symbology settings, I set 9.36 as the upper range of the graduated choropleth map using the color gradation, to see which tracts or ZIP codes are below the statewide average. Maps 1 and 2 show in shaded color which tracts have a poverty percentage greater than the state average. 

Using the count tool analysis inQGIS, I calculated how many sites are in each census tract. I exported an Excel sheet with the count tool and calculated which sites are in areas with greater than the statewide poverty average. Finally, with a pivot table, I found that a majority, 67%, of phosphorus sites in Florida are located in census tracts that have a greater poverty percentage than the state average. By following ZIP codes, 90% of phosphorus sites in Florida are located in ZIP codes that have more poverty than the state average.

## Race analysis

I repeated the same process with race, looking at percentages of the population that identify in U.S. Census Bureau data as white versus non-white, once again collecting the data from [Census Reporter](https://censusreporter.org/tables/B02001/). I downloaded Table B02001: Race for census tract and ZIP code. In this case, only 42% of phosphorus sites are located in census tracts that have a greater non-white population percentage, which is 32% in Florida. However, the tract with the second most number of sitetract ct 161 in Bradley Junction, is above the state average with a 46% non-white population. When looking at demographics by ZIP code, 34% of phosphorus sites have a greater non-white population percentage than the state average.

## Visualizations

After analyzing poverty and race data in QGIS, I created charts and maps with [Datawrapper](https://www.datawrapper.de/), a free data visualization tool. 

## Visualization 1: Florida Phosphate Sites

The first of the visualizations below depicts where each of the 78 sites are located in the state. I selected the 2020 Florida census tract map. Then, I imported the Florida phosphate site coordinates from my excel sheet into Datawrapper. Then, I set the view to phone and the circle symbol to size 9 for mobile accessibility. Next, I made the map zoomable. Under the annotate settings, I added a headline, description, notes, data source and link and byline. Finally, I edited the tooltips for “{{ facility }}” to be the title and “{{ site }} in {{ city }}” as the caption. When you hover over the symbols, these tooltips will appear. 

Accompanying text box: 
The Sunshine State lies atop phosphate rock, deposited by primeval seas. This phosphate backbone is located largely in the central part of the state in Polk, Hardee, Manatee and Hillsborough counties, which together make up the Bone Valley.

Link: https://datawrapper.dwcdn.net/nWU2N/11/

Embed code: <iframe title="Florida Phosphate Sites" aria-label="Map" id="datawrapper-chart-nWU2N" src="https://datawrapper.dwcdn.net/nWU2N/11/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="454" data-external="1"></iframe><script type="text/javascript">!function(){"use strict";window.addEventListener("message",(function(a){if(void 0!==a.data["datawrapper-height"]){var e=document.querySelectorAll("iframe");for(var t in a.data["datawrapper-height"])for(var r=0;r<e.length;r++)if(e[r].contentWindow===a.source){var i=a.data["datawrapper-height"][t]+"px";e[r].style.height=i}}}))}();
</script>







## Visualization 2: Bone Valley Poverty Peak

Next, I created a choropleth map to depict the census tracts above and below the state poverty average. I imported a chart from QGIS that included information on census tract GEOID, name, poverty percent and status (above or below the state average). Next, I changed the settings to phone. The color scale is for poverty percent relative to the state poverty percentage average. I adjusted the color palette for the project color scheme, with green representing less poverty than the state average and brown representing more poverty than the state average, 9.4% according to the U.S. Census Bureau. I chose continuous quintiles to depict the color gradation and set the state average as the center for the custom range. The format I set to 0.0%, and I made the map zoomable. Under the annotate settings, I added a headline, description, notes, data sourcelink and byline. Next, I added a text annotation saying “Most sites in Census Tract 148.02, Polk County” in 12 px and a curved line pointing to the tract. Finally, I customized the tooltip to have “{{ name }}” as the title and “{{ Poverty Percent }}% poverty, <b> {{ status }} </b> the statewide average.” 

Accompanying text box: 
Lance Kautz with the FDEP’s Mining and Mitigation Program, said phosphate mines, plants and gypsum stacks require maintaining dam integrity for the clay settling areas and surface water quality. He noted that all three sites can impact groundwater and require monitoring of water that enters and exits.

“Human health is directly tied to environmental health,” Kautz said. “Having good quality groundwater and good quality surface water has a net benefit to the human health of the surrounding area.”

Mosaic, which operates most of North America’s phosphate production, said it inspects gypsum stacks daily and monitors groundwater. 

But some poor communities in Central Florida bear the brunt of the phosphate threat. 


Link: https://datawrapper.dwcdn.net/j3heh/5/

Embed code: <iframe title="Bone Valley Poverty Peak" aria-label="Map" id="datawrapper-chart-j3heh" src="https://datawrapper.dwcdn.net/j3heh/5/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="503" data-external="1"></iframe><script type="text/javascript">!function(){"use strict";window.addEventListener("message",(function(a){if(void 0!==a.data["datawrapper-height"]){var e=document.querySelectorAll("iframe");for(var t in a.data["datawrapper-height"])for(var r=0;r<e.length;r++)if(e[r].contentWindow===a.source){var i=a.data["datawrapper-height"][t]+"px";e[r].style.height=i}}}))}();
</script>





## Visualization 3: Phosphate and Poverty are Co-located

Next, I created two pie charts to depict the ZIP codes and census tracts that have poverty levels above and below the state average. For the data upload, I input the percentages above and below. I selected the phone settings and pie size to 75%, largest first. The colors I selected from the project scheme, and the larger values are darker. The number format is 0.0% with the labels inside, showing labels and values. Finally, I added a headline, description, notes, data source and link and byline, under the annotate settings. 

Accompanying text box: 
According to analysis of site data from the United States Geological Survey, the Florida Department of Environmental Protection and poverty data from the U.S. Census Bureau, a majority of phosphorus sites are located in areas with greater than the state average poverty level – 67% for census tracts and 90% for ZIP codes. 

Link: https://datawrapper.dwcdn.net/4i12w/4/

Embed code: <iframe title="Phosphate and Poverty are Co-located" aria-label="Pie Chart" id="datawrapper-chart-4i12w" src="https://datawrapper.dwcdn.net/4i12w/4/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="486" data-external="1"></iframe><script type="text/javascript">!function(){"use strict";window.addEventListener("message",(function(a){if(void 0!==a.data["datawrapper-height"]){var e=document.querySelectorAll("iframe");for(var t in a.data["datawrapper-height"])for(var r=0;r<e.length;r++)if(e[r].contentWindow===a.source){var i=a.data["datawrapper-height"][t]+"px";e[r].style.height=i}}}))}();
</script>




## Visualization 4: More Poverty by Phosphate

Next, I created a bar chart to compare the state average poverty rate, 9.36%, with the top five zip codes and census tracts that host the most number of phosphorus sites. I uploaded these six numbers with the locations/titles. Next, I chose the phone view setting, label alignment to the left and shown values to the right. The number format is 0.0%. I made the max on the custom range 100, so the percentages would appear accurately. The bars appear in order of state average with the top five census tracts and zip codes. I highlighted the state average and added a headline, description, notes, data source and link and byline under the annotate settings. 

Accompanying text box: 
Mulberry and Bradley Junction, ZIP codes 33860 and 33830, with more phosphorus sites than any other location, also have higher poverty rates than the state average.

Link: https://datawrapper.dwcdn.net/PXueA/3/

Embed code: <iframe title="More Poverty By Phosphate" aria-label="Bar Chart" id="datawrapper-chart-PXueA" src="https://datawrapper.dwcdn.net/PXueA/3/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="297" data-external="1"></iframe><script type="text/javascript">!function(){"use strict";window.addEventListener("message",(function(a){if(void 0!==a.data["datawrapper-height"]){var e=document.querySelectorAll("iframe");for(var t in a.data["datawrapper-height"])for(var r=0;r<e.length;r++)if(e[r].contentWindow===a.source){var i=a.data["datawrapper-height"][t]+"px";e[r].style.height=i}}}))}();
</script>




## Visualization 5: Incomes Lower Near Phosphate

For the last data visualization, I depicted the number of phosphorus sites per  zip code compared to median income with a scatter plot. First, I uploaded the number of sites per ZIP code and each ZIP code’s median income. Next, I set the view to the phone setting. The horizontal axis is median income, and the vertical is the number of sites. I left the format as automatic. Then, I added a headline, description, notes, data source and link and byline under the annotate settings. Finally, I edited the tooltips for “{{ n }} sites in {{ zip }}” to be the title and “${{ FORMAT(medianincome, "0,0") }} median income” for the caption. 

Accompanying text box: 
The ZIP codes with the highest number of phosphorus  sites also tend to have lower median incomes.

Link: https://datawrapper.dwcdn.net/eVyPL/8/

Embed code: <iframe title="Incomes Lower Near Phosphate" aria-label="Scatter Plot" id="datawrapper-chart-eVyPL" src="https://datawrapper.dwcdn.net/eVyPL/8/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="370" data-external="1"></iframe><script type="text/javascript">!function(){"use strict";window.addEventListener("message",(function(a){if(void 0!==a.data["datawrapper-height"]){var e=document.querySelectorAll("iframe");for(var t in a.data["datawrapper-height"])for(var r=0;r<e.length;r++)if(e[r].contentWindow===a.source){var i=a.data["datawrapper-height"][t]+"px";e[r].style.height=i}}}))}();
</script>




## Conclusions

What strikes me the most about the results is that, among the three census tracts with the most phosphorus sites, the top two have higher poverty rates, but the third does not. All are in Polk County. Due to the highly disproportionate number of phosphorus sites in this County, the heavy burden of phosphorus mining for the whole country falls in this central part of the state regardless of other demographic descriptions. It’s an interesting area of Florida, with many more dynamics to explore through continued reporting as to the reasons behind the divide in poverty and race demographics and how phosphorus has helped shape destiny.

***
***

## _**From Abigail Hasebroock (UF student), who looked at trends over time in fertilizer use (story here: (https://projects.wuft.org/priceofplenty/futures/fertilizer-flatline/)):**_
# Fertilizer Flatline

### Where you found the data
Florida Department of Agriculture and Consumer Services Fertilizer Licensing and Tonnage [Reporting](https://www.fdacs.gov/Agriculture-Industry/Fertilizer-Licensing-and-Tonnage-Reporting) 
### How you modified it  *JOAN MEINERS CONDUCTED THIS BUT I AM RECORDING IT FOR THE PURPOSE OF THE ASSIGNMENT. SHE DID THIS PART.
Each fiscal year came in its own spreadsheet. The tonnage sale year totals were put into an Excel spreadsheet for each year from 2017 to 2021 according to the fiscal year numbers. For this graph, the data was further simplified to just the number of licenses and total number of tonnage for each year. 
### How it could be reproduced 
I put the data in Excel and then transferred it to DataWrapper. I chose to make a line graph, and then followed these steps to achieve the above results
Refine Tab:
Horizontal axis
Tick marks selected
Vertical axis
Linear grid lines selected
Grid lines “show” selected
Auto grid labels
Left
Customize lines
Chose the base color according to the color palette defined by the story series and input the correct hex code 
Labeling
Right
Selected “draw lines connecting labels to lines”
Selected “show tooltips”
Customize symbols
Selected “line symbols”
Circle shape on “every point”
Size = 3.5, Opacity = 1

***
***

## _**For the analyses included in the story by Alan Halaly (UF student), who looked at the vulnerability of phosphorus mining sites to storms (story here: (https://projects.wuft.org/priceofplenty/justice/when-the-storm-hits/)):**_
# When the Storm Hits

### The analyses described below were completed by Joan Meiners primarily to check conclusions for Katie Delk's story, but were used to add a small amount of investigative detail to Alan Halaly's story.
This is the text in Alan Halay's story to which the following methodology applies:

_"Three central Florida ZIP codes located in the towns of Mulberry, Bartow and Fort Meade carry most of the burden of phosphate mining for the nation, with the highest U.S. concentration of plants, mines and stacks, according to a WUFT News analysis of phosphorous sites including mines, plants and phosphogypsum stacks. Out of 74 total sites in more than 800 Florida ZIP codes, these three locations host 19, 15 and 11 sites each, respectively, compared to a statewide average of less than one site per 10 ZIP codes."_

### Steps:
1. Phosphorus plant/mine/stack data compiled by Katie Delk (see detailed methodology above)
2. Reformat column titles, remove extra header rows, save as csv
3. Remove duplicates and year column, clean up some name spelling
4. Find sociodemographic Census data for Florida to join with Katie's data to look at aspects of race and income
5. Copy list of ZIP codes in Florida to use to confine Census data, with details on each ZIP code size, population and city/county names
6. Start code at file: PhosphorusPlants_katie.R
7. Load data listed above and limit site list to Florida ZIP codes (Katie's original data included sites in other states as well)
8. Tally facilities per ZIP code
9. Clean and modify various datasets, for example by removing duplicate rows in income data, by adding a column in the census file for just the five digit zip code, from their ZCTA5, by changing a few columns to numeric type variables or by creating a column of income totals divided by 1000 (see code for full list of cleaning and modifying changes)
10. Join all datasets so that eventually there is just one file with all of the above information
11. Sort list to show ZIP codes with the most phosphorus sites and their population, location, demographics, income, etc. Export this file for use in Alan's story
12. Build mixed effects models to analyze significance of race and income in site abundance for Katie's story

***
***