# Bike Counter Data

The data described below is collected via automatic counters in Edinburgh, operated by the City of Edinburgh Council (CEC) cycle team. The bulk of these counters are installed on off-road cycle paths. The devices themselves are relatively unobtrusive green boxes on poles, like the one illustrated below. 

![CEC Bike counter from Middle Meadow Walk](https://github.com/edinburghlivinglab/bike-data/blob/master/images/bike-counter-mmw.jpg)


By contrast, the "Danish style" counter shown below [is operated by Sustrans](https://www.sustrans.org.uk/news/danish-style-cycle-counters-first-scotland) rather than City of Edinburgh Council, and the raw data is not readily available. However, it could in principle be scraped from the website of the Danish operator ITS Teknik, such as [this page for the Sustrans counter on Middle Meadow Walk](http://www.bicyclecounter.dk/BicycleCounter/BC_Scotland_BC1.jsp).

![SUSTRANS bike display from Middle Meadow Walk](https://github.com/edinburghlivinglab/bike-data/blob/master/images/sg-bike-display.jpg)

---

The two University of Edinburgh MSc projects listed below have explored the CEC bike counter data in some detail.

**Andreea Pascu MSc Project (2016):** *Detecting Trends in Bike Count Data in Edinburgh*

![Heat map of cycle path usage in Edinburgh](https://github.com/edinburghlivinglab/bike-data/blob/master/images/cycle%20path%20heatmap.jpg)


* [Thesis (PDF)](https://drive.google.com/open?id=0B1UcThaXTgN7UUczTW5NLTFHUnc)

* GitHub repo for code and data: https://github.com/andreeaPascu/BikeCountsInEdinburgh

* Data (CSV) from Pascu's work published on CEC Open Data Portal: [Bike Counter data set](http://data.edinburghopendata.info/dataset/bike-counter-data-set-cluster)

* [SQLite Database (183 Mb)](https://drive.google.com/open?id=0B1UcThaXTgN7Y0NRblJlNDBkWTA) of underlying data

* [Webapp demo of online project](https://drive.google.com/file/d/0B40hJsbi5gIsbjhMNkR6MXJFdWs/view)

---

**Ferdinand Andre Ginting Munthe MSc Project (2017):** *Exploring Edinburgh Bike Count Data through Data Visualisation*

![Screenshot of map showing location of bike counters](https://github.com/edinburghlivinglab/bike-data/blob/master/images/01-map.jpg)

* Thesis &mdash; contact me
<!--[Thesis (PDF)](https://drive.google.com/open?id=0B1UcThaXTgN7aHEwSTY4TjRLbDQ)-->

* [System demo](http://playground.eca.ed.ac.uk/~s1563697/bikecount/) &mdash; NB The home page is meant to display a news feed, but this is currently not working. To view maps and graphs, go to the **Cycle** tab and look at one of the sub-menu items such as http://playground.eca.ed.ac.uk/~s1563697/bikecount/map_summary.php. You need to set the date range to between 2016 and mid-2017. [To-do: figure out the exact start and end dates]

* [Sample data set](https://drive.google.com/open?id=0B1UcThaXTgN7MzNIWno4dXhGaDQ) from CEC, Jan-Feb 2017

> The data that we received weekly is in a compressed file. Inside the file, there are 34 spreadsheets generated from 34 counters. Sometimes we get weekly data that only has 31 or 33 files, probably caused by errors at specific counters. Each file contains the weekly data of a counter. All the files are in .xls format with multiple sheets. The first two are the count data of channel 1 and channel 2. The third one is the weekly summary, which contains the average from the two previous sheets. The last one contains graphs that represent the data.

* Project code &mdash; contact me

# Strava Metro Data

The Urban Big Data Centre in Glasgow [hosts anonymised Strava Metro data for Scotland](http://ubdc.ac.uk/data-services/data-catalogue/transport-data/), though you have to request a licence to use the data. 

**Daniel Patterson 2017, University of Glasgow, MSc in Urban Studies (2017)** *Using Crowdsourced Data to Understand the Demand for Cycling on Streets With Varying Levels of Bikeability*

> This study used a mixed effect linear regression model with crowdsourced Strava Metro data to understand how built and natural environment factors impacted cycling in the City of Edinburgh, Scotland. Bikeability was quantified for each road link and included into the model as a predictor. An interaction term was included to understand how air temperature impacts the demand for cycling on streets with varying levels of bikeability. Results suggest that both weather and bikeability play a significant role in the demand for cycling.

* Thesis &mdash; contact me



# 2011 Census Data

* [Spokes review of Edinburgh cycling data from 2011 Census](http://www.spokes.org.uk/documents/technical-and-research/census-data/)

* Visualisation of [commuting to work by bike in Edinburgh](http://commute.datashine.org.uk/cycle.php#zoom=13&lon=-3.2100&lat=55.9400) by [Oliver O'Brien](http://oobrien.com/about-me/)

# Manual counts

## CEPATS Data

![CEPATS count locations](https://github.com/edinburghlivinglab/bike-data/blob/master/images/CEPATS-locations.jpg)

The [Central Edinburgh Passenger and Transport Studies (CEPATS) data](http://www.edinburghopendata.info/dataset/central-edinburgh-passenger-and-transport-studies) was collected by the CEC, and is a manual count of all vehicles, including bicycles, that enter and exit a notional 'cordon' around the city on a particular day, for the years 2010&ndash;2013. The data is in Excel format. 

## Spokes Traffic Counts

Spokes carries out [a manual count of traffic on Lothian Road and Forrest Road](http://www.spokes.org.uk/documents/papers-documents/spokes-traffic-counts/) every May and November since 2006.

## OpenStreetMap &mdash; work by Tim Foster

* Example query by which pulls back all cyclepaths and cycle routes from OpenStreetMap: http://overpass-turbo.eu/s/fd6
* Website (takes 15 seconds to load) which ranks the cycle paths across Scotland and compares them against Amsterdam (using OpenStreetMap + census data): https://opendata.shinyapps.io/shinyapp/
* Code for website: https://github.com/fozy81/bikr

## Design for Informatics Student Projects

See http://edinburghlivinglab.org/projects/active-travel-in-inverleith/ for projects carried out in 2014, especially

* Brains on Bikes
* Rate Your Cycle Routes
* WayOkay