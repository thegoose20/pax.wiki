# Directory: pax
* **agtInfo.js** Displays the symbol (flower) and details (core information) of the agreement from the map or horizontal timeline on which a user hovers or clicks
* **agtInfoV.js** Displays the details (core information) of the agreement from the vertical timelines on which a user hovers or clicks 
* **filterInfo.js** Displays selected Country/Entity (Con) filters from the Country/Entity dropdown list in the top selecter for the map and horizontal timeline
* **select.js** Controls which agreements are displayed in the horizontal timeline and map based on filters chosen in the top selecter

* **style-grid.css** CSS style for the main page with a grid layout of the iframes for each visualization and selecter (seven in total)
* **select-style.css** CSS styles for the the top and bottom selecters (on the left of the webpage)

* **index.html** Main visualization webpage of iframes for each visualization and selecter (seven in total)
* **select.html** Top selecter to the left of the horizontal timeline and map that provides temporal, geographic, and categorical filters (specifically: Start Year and End Year, Country/Entity, and Human Rights Framework; Political, Economic, Military, and Territorial Power Sharing; Transitional Justice Past Mechanism, and Women, Girls and Gender)
* **vertical-select.html** Bottom selecter to the left of the vertical timelines that provides categorical filters (specifically: Human Rights Framework; Political, Economic, Military, and Territorial Power Sharing; Transitional Justice Past Mechanism, and Women, Girls and Gender)

* **PAX_with_additional.csv** Original source data file for all visualizations from the Peace Agreements Database (PA-X)

***

# Directory: viz/map
* **index.html** Generates map with Leaflet and agreement symbols (flowers) with D3
* **json/paxMapData1_02092018.json** Current agreements data file for the map visualization
* **countrygeo.json** Country data file for the map visualization
* **agreements3.json** Initial (now outdated) agreements data file for the map visualization
* **js/leaflet1.js** Javascript file for constructing the Leaflet map
* **dist** (Under construction) Export the map visualization
* **d3** Directory of D3 version 3 used to draw the agreements' symbols (flowers) for the map visualization
* css/leaflet1.css** CSS styles for the map visualization

***

# Directory: viz/timeline
* **index-t-chronology.html, -datCounts.html, -yearly.html, -proportions.html** Webpages for the four horizontal timeline views (listed in order from left to right) that are displayed in the top right iframe of the main visualization webpage
* **index-t-verticalA.html, -verticalB.html, -verticalC.html** Webpages for the three vertical timelines that are each displayed in an iframe at the bottom right of the main visualization webpage (A, B, and C run left to right on the webpage)

* **timeline-chronology.js, -datCounts.js, -yearly.js, -proportions.js** Generate four horizontal timeline views (listed in order from left to right) with D3 that are displayed in the top right iframe of the main visualization webpage
* **timeline-verticalA.js, -verticalB.js, -verticalC.js** Generate three vertical timelines with D3 that are each displayed in an iframe at the bottom right of the main visualization webpage (A, B, and C run left to right on the webpage)
* **vert-select.js** Updates the vertical timelines visualization based on the codes selected to the left, and the agreements hovered or selected on the vertical timelines
* **vert-selectA.js, -selectB.js, -selectC.js** Updates vertical timelines A, B, and C, respectively when the webpage is reloaded or a country/entity is selected from the dropdown lists
* **vertAgtInfo.js** Displays the selected categories (codes) chosen from the bottom selecter which filter the agreements that all three vertical timelines display

* **t-style.css** CSS styles for all timelines (horizontal, left vertical, middle vertical, and right vertical)
* **vertical-t-style.css** CSS styles for the three vertical timelines

* **saveSVGAsPNG** Files for exporting PNG images of the timelines (on the timeline webpages (html files) there are four buttons for the four timelines to generate a PNG file for each individually)


***

# Directory: timeline/data
* **paxTimelineData_02092018.csv** Source data file for the four timeline visualizations, generated in PA-X_dataAnalysis.ipynb from PAX_with_additional.csv
* **startYearTags.csv** Source data file for the top selecter's dropdown list of Start Year radio buttons, , generated in PA-X_dataAnalysis.ipynb from PAX_with_additional.csv
* **endYearTags.csv** Source data file for the top selecter's dropdown list of End Year radio buttons, generated in PA-X_dataAnalysis.ipynb from PAX_with_additional.csv
* **conTags.csv** Source data file for the Country/Entity dropdown lists for the top selecter and three vertical timelines, generated in PA-X_dataAnalysis.ipynb from PAX_with_additional.csv
* **PA-X_dataAnalysis.ipynb** Exploratory analysis and data file creation for the map and timeline visualizations
