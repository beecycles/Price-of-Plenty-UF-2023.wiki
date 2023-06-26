## **Data methodology on where the data came from, what was done to it before the code picks up and how visualizations were completed for the following stories**

 * [In the Shadow of Phosphate: A Data Story on Life Near Industry in Florida, by Katie Delk](https://projects.wuft.org/priceofplenty/justice/in-the-shadow-of-phosphate-a-data-story-on-life-near-industry-in-florida/)
 * [Fertlizer Flatline?, by Abigail Hasebroock](https://projects.wuft.org/priceofplenty/futures/fertilizer-flatline/)
 * [When the Storm Hits, by Alan Halaly](https://projects.wuft.org/priceofplenty/justice/when-the-storm-hits/)

***
***

### _**From Katie Delk (UF student), who took a data-intensive look at injustices of where phosphorus sites in Florida are located and made a series of visualizations (story here: https://projects.wuft.org/priceofplenty/justice/in-the-shadow-of-phosphate-a-data-story-on-life-near-industry-in-florida/):**_

# In the Shadow of Phosphate: A Data Story on Life near Industry in Florida

## Purpose of the Project

### Florida is home to a majority of the nation’s phosphate mining for fertilizer production. The industry has brought a heavy burden of mines, plants and gypsum stacks, which are mountains of phosphate mining waste, to certain central and northern regions of the state. Past analyses have found that [communities of color](https://psci.princeton.edu/tips/2020/8/15/racial-disparities-and-climate-change) and lower-income areas are often disproportionately affected by environmental hazards like pollution. This issue is complex and measurable in racial patterns, income level, education access and health status near mining.

### News coverage has highlighted [Black communities in Louisiana’s Cancer Alley](https://www.wwno.org/coastal-desk/2023-03-21/cancer-alley-residents-sue-parish-over-cramming-industrial-plants-into-black-communities) that fight back against disproportionate impacts of pollution from industry in their neighborhoods, but has only alluded to Florida counties with high poverty rates such as [Bradford and Union](https://floridaphoenix.com/2023/01/26/this-time-in-florida-the-davids-beat-goliath-in-an-environmental-battle/) fighting back against mines.

### I compiled a series of data visualizations that show the poverty rates, median income and racial demographics of census tracts and ZIP codes surrounding Florida gypsum stacks.Together, these analyses serve to identify the communities most impacted by these sites. The data methodology follows:.

## Assembling the initial list of sites

### I assembled all 25 phosphogypsum stack sites in Florida from the [Florida Department of Environmental Protection](https://geodata.dep.state.fl.us/maps/florida-gypsumstacks) Geospatial Open Data page on Florida Gypsumstacks. The data was updated on Feb. 20, 2023 and indicates that four of the 25 are still active. I added ZIP codes to three of the addresses that didn’t have them and converted each individually to coordinates. Then, I made sure the addresses and coordinates were correct on Google Maps.

### I also assembled data sets for phosphate mines and plants from the [U. S. Geological Survey](https://mrdata.usgs.gov/mrds/find-mrds-graded.php)’s Mineral Resources Data System and analyzed that dataset as well. But during fact checking, I discovered that the USGS raw data contained many errors, including inaccurate numbers of mine and plant sites and many repeat sites that were not straightforward to remove. I decided to limit the analyses to gypstacks given that data’s reliability and reflection of industry past and present.

### According to Lance Kautz with the FDEP’s Mining and Mitigation Program, mines are located near plants for the transportation of phosphate and other byproducts. Both plants and mines require maintaining dam integrity for the clay settling areas and surface water quality. All three types of sites, including gypstacks, can impact groundwater, Kautz said.

### “Human health is directly tied to environmental health,” Kautz said in an interview for this project. “Having good quality groundwater and good quality surface water has a net benefit to the human health of the surrounding area.”

### Therefore, the results described below are using gypstack location data only.

## Poverty analysis

### My first question for analysis was: Are gypstacks in Florida most likely to be located in areas with higher poverty rates? The trend suggests that they are.

### I used Quantum Geographic Information System (QGIS), a free, open-source software, to analyze poverty levels overlaid with the 25 Florida gypstacks in U.S. Census tracts and ZIP codes. I analyzed census tracts and ZIP codes independently of each other. Plotting the locations of the sites reveals that they are concentrated in an area of Central Florida known as Bone Valley, with six gypstacks in the city of Mulberry, census tract 148.02, according to the QGIS analysis of census tracts, and some in North Florida. 

### I downloaded the Table B17026: Ratio of Income to Poverty Level of Families by census tract and ZIP codes as a Shapefile from [Census Reporter](https://censusreporter.org/data/table/?table=B17026&geo_ids=04000US12,140%7C04000US12,860%7C04000US12&primary_geo_id=04000US12). The below-poverty state average is 9.36%. After importing both the coordinates of the sites and the poverty shapefiles into QGIS, I edited the properties of the poverty shapefile by removing all columns at the poverty line and above, created a column for the total below the poverty line and the percentage of the total below the poverty line per tract and ZIP code (TotPov / Total * 100). Then, under the symbology settings, I set 9.36 as the upper range of the graduated choropleth map using the color gradation, to see which tracts or ZIP codes are below the statewide average. Maps 1 and 2 show in shaded color which tracts have a poverty percentage greater than the state average. 

### Using the count tool analysis in QGIS, I calculated how many sites are in each census tract. 
I exported an Excel sheet with the count tool and calculated which sites are in areas with greater than the statewide poverty average. Finally, with a pivot table, I found that a majority, 88% gypsum stacks are located in ZIP codes exceeding the statewide poverty average.


### Map 1: The red census tracts depict those that contain gypstacks and have higher poverty rates than the state average, 9.36%.


### Map 2: The red ZIP codes depict those that contain gypstacks and have higher poverty rates than the state average, 9.36%.


## Race analysis

### I repeated the same process with race, looking at percentages of the population that identify in U.S. Census Bureau data as white versus non-white, again collecting the data from [Census Reporter](https://censusreporter.org/data/table/?table=B02001&geo_ids=04000US12,860%7C04000US12&primary_geo_id=04000US12). I downloaded Table B02001: Race for census tract and ZIP code, for 5-year analysis. 64% of gypsum stacks have a greater non-white population percentage than the state average.


### Map 3: The red ZIP codes depict those that contain gypstacks and have higher non-white population percentages than the state average, 32.3%.

## Visualizations

### After analyzing poverty and race data in QGIS, I created charts and maps with [Datawrapper](https://www.datawrapper.de/), a free data visualization tool. 

## Visualization 1: Florida Phosphogypsum Stacks

### The first of the visualizations below depicts the locations of Florida’s 25 gypstack sites. I selected the 2020 Florida census tract map. Then, I imported the site coordinates from my Excel sheet into Datawrapper. I set the view to phone and the circle symbol to size 9 for mobile accessibility. Next, I made the map zoomable. Under the annotate settings, I added a headline, description, notes, data source and link and byline. Finally, I edited the tooltips for “{{ facility }}” to be the title and “{{ site }} in {{ city }}” as the caption. When you hover over the symbols, these tooltips will appear. 

### Accompanying text box: 
### The Sunshine State lies atop phosphate rock, deposited by primeval seas. [This phosphate backbone](https://projects.wuft.org/priceofplenty/elemental/phosphate-floridas-hidden-backbone/) is located largely in the central part of the state in Polk, Hardee, Manatee and Hillsborough counties, which together make up the Bone Valley. This map shows where each of 25 gypsum stacks are located relative to Census tract outlines. Census tract 148.02, encompassing the city of Mulberry, has six gypstacks, the most in Florida.

### Link: https://www.datawrapper.de/_/nWU2N/

## Visualization 2: Bone Valley Poverty Peak

### Next, I created a choropleth map to depict the census tracts above and below the state poverty average. I imported a chart from QGIS that included information on census tract GEOID, name, poverty percent and status (above or below the state average). Next, I changed the settings to phone. The color scale is for poverty percent relative to the state poverty percentage average. I adjusted the color palette for the project color scheme, with lighter green representing less poverty than the state average of 9.36% and darker green representing more poverty than that average. I chose continuous quintiles to depict the color gradation and set the state average as the center for the custom range. The format I set to 0.0%, and I made the map zoomable. Under the annotate settings, I added a headline, description, notes, data sourcelink and byline. Next, I added a text annotation saying “Most sites in Census Tract 148.02, Polk County” in 12 px and a curved line pointing to the tract. Finally, I customized the tooltip to have “{{ name }}” as the title and “{{ Poverty Percent }}% poverty, <b> {{ status }} </b> the statewide average.” 

### Accompanying text box: 
### Lance Kautz, a regulator with the Florida Department of Environmental Protection’s Mining and Mitigation Program, said phosphate mines, fertilizer plants and gypsum stacks require monitoring of all water going in and out for both dam safety and water-quality.

### “Human health is directly tied to environmental health,” Kautz said. “Having good quality groundwater and good quality surface water has a net benefit to the human health of the surrounding area.”
Mosaic, which operates most of North America’s phosphate production, said it inspects gypsum stacks daily and monitors groundwater.

### Lower-income communities in Central Florida bear the brunt of health and safety threats from mining industry activities, which include a [history of spills](https://projects.wuft.org/priceofplenty/justice/when-the-storm-hits/) from gypsum stacks. In this second map, the color scale shows the poverty percent relative to the state average. Light green represents less poverty than the state average and dark green represents more poverty than the state average, which is 9.36%, according to the U.S. Census Bureau. 

### Link: https://www.datawrapper.de/_/j3heh/

## Visualization 3: Phosphate and Poverty are Co-located

### Next, I created two pie charts to depict the percentage of ZIP codes and census tracts with poverty levels above and below the state average. I selected the phone settings and pie size to 75%, largest first. The colors I selected from The Price of Plenty color palette, with  higher poverty values darker. The number format is 0.0% with the labels inside, showing labels and values. Finally, I added a headline, description, notes, data source and link and byline, under the annotate settings. 

### Accompanying text box: 
### Analysis of gypstack site data from the Florida Department of Environmental Protection and poverty data from the U.S. Census Bureau shows that a majority of gypstacks are located in areas with greater than the state average poverty level – 88% of Florida ZIP codes that have at least one gypstack within their boundaries has higher than average poverty rates. 

### Link: https://www.datawrapper.de/_/4i12w/


## Visualization 4: More Poverty by Phosphate

### Next, I created a bar chart to compare the state average poverty rate, 9.36%, with the top five ZIP codes and census tracts with the most gypstack sites. I uploaded these numbers with the locations as titles. Next, I chose the phone view setting, label alignment to the left and shown values to the right. The number format is 0.0%. I made the max on the custom range 100, so the percentages would appear accurately. The bars appear in order of state average with the top five census tracts and ZIP codes. I highlighted the state average and added a headline, description, notes, data source and link and byline under the annotate settings. 

### Accompanying text box: 
### These bar charts show the top five ZIP codes that host the most gypstacks relative to the state average poverty rate, 9.36%, and average racial make-up. 
### Bradley Junction and Mulberry, ZIP codes 33830 and 33860, have more gypstacks than any other location in Florida and also have higher poverty rates than the state average.

### Link: https://www.datawrapper.de/_/PXueA/


## Visualization 5: More Non-White Near Phosphate

### Next, I created a bar chart to compare the state average non-white population rate, 32.3%, with the top five ZIP codes and census tracts with the most gypstacks. I uploaded these numbers with the locations/titles. Next, I chose the phone view setting, label alignment to the left and shown values to the right. The number format is 0.0%. I made the max on the custom range 100, so the percentages would appear accurately. The bars appear in order of state average with the top five census tracts and zip codes. I highlighted the state average and added a headline, description, notes, data source and link and byline under the annotate settings. 

### Link: https://www.datawrapper.de/_/RCLuw/


## Visualization 6: Incomes Lower Near Phosphate

### For the last data visualization, I graphed the number of gypsum stacks per ZIP code against that ZIP code’s median income in a scatter plot. First, I uploaded the number of sites per ZIP code and each ZIP code’s median income. Next, I set the view to the phone setting. The horizontal axis is median income, and the vertical is the number of sites. I left the format as automatic. Then, I added a headline, description, notes, data source and link and byline under the annotate settings. Finally, I edited the tooltips for “{{ n }} sites in {{ zip }}” to be the title and “${{ FORMAT(medianincome, "0,0") }} median income” for the caption. 

### Accompanying text box: 
### Finally, a look at how ZIP codes with the highest number of gypstacks relate to median incomes suggests that the most sites are located in areas with lower median incomes.

### Link: https://www.datawrapper.de/_/eVyPL/


## Conclusions

### As hypothesized, I found evidence that the burden of the phosphate industry tends to be greater in areas of Florida with lower income and a higher non-white population percentage. What strikes me the most about these results is that, among the three census tracts with the most phosphate sites, the top one has higher poverty rates than the state average, but the second two do not. All are in Polk County in Central Florida. Due to the highly disproportionate number of phosphorus sites in this county, the heavy burden of phosphorus mining for the whole country falls in this central part of the state regardless of other demographic descriptions. The data suggest many more dynamics to explore through continued reporting as to the reasons behind the divide in poverty and race demographics and how phosphorus has helped shape Florida’s environmental destiny.
***
***

## _**From Abigail Hasebroock (UF student), who looked at trends over time in fertilizer use (story here: https://projects.wuft.org/priceofplenty/futures/fertilizer-flatline/):**_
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

## _**For the analyses included in the story by Alan Halaly (UF student), who looked at the vulnerability of phosphorus mining sites to storms (story here: https://projects.wuft.org/priceofplenty/justice/when-the-storm-hits/):**_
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