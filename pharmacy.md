[Home](index.html) | [About](about.html) | [Resume](resume.html) | [COVID-19](covid.html) | [Kilauea](kilauea.html) | [Wildfire](wildfire.html) | [Pharmacy Access](pharmacy.html)

---

# Vermont Pharmacy Access During Flooding

**Tools:** ArcGIS Online  
**Completed:** December 2026

![Map showing pharmacy accessibility across Vermont during flooding](images/Vermont_Pharmacy_Access.png)

*Interactive map, live as of December 2026: [View the Vermont Pharmacy Access Analysis](https://rccgis24.maps.arcgis.com/apps/mapviewer/index.html?webmap=d24680a21660486e8dbdfa56a1f5ca08)*

## The question

How did road closures caused by the July 2023 flooding in Vermont affect residents' access to pharmacies?

## Data

This project uses pharmacy locations, simulated pharmacy staffing data based on a student survey, county subdivision population data, road networks, and road closure information from the July 2023 Vermont flooding event.

## Method

I used ArcGIS Online to create a 40-mile buffer around Vermont to account for populations outside the state. I used prepared 30-minute travel areas representing normal conditions and conditions during flooding. Using the Summarize Within tool, I calculated the population within each travel area and determined the ratio of pharmacy staff per 10,000 people. I then summarized these ratios by county subdivision and created bar charts to compare access across rural, micropolitan, and metropolitan areas.

## A design choice I made and why

I used a purple color scheme to represent pharmacy accessibility during flooding. Darker areas represent higher supply-to-demand ratios, while lighter areas represent lower ratios. This makes it easier to identify communities that may have limited access to pharmacy services.

## A limitation of this map

The pharmacy staffing information is simulated rather than actual staffing counts. The analysis also assumes that residents can travel by vehicle and does not account for individual transportation limitations or changes in road conditions throughout the flooding event.

## What I would do differently

I would expand this analysis to include hospitals, urgent care facilities, fire stations, and ambulance resources. Working in emergency services, I think this type of analysis could help identify communities that may become isolated during a disaster and help determine where additional emergency resources should be placed.

---

[Back to all projects](index.html)
