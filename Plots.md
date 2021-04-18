# Plots
This section of the documentation explains the plots and the data basis for them. 

## Naming

Just like the CSV files, the plots are named according to a strict scheme. This is explained below:

|Abbreviation  |Sense  | Further explanations|
--- | --- | ---
|**Period**|||
|*timeseries*|whole period|shows the entire time since the beginning of the pandemic|
||||
|**Used data**|||
|*c*|cases|reported infection cases|
|*d*|deaths|reported death cases|
|*r*|recoverd|reported recovered cases|
||||
|**Used dates**|||
|*r*|reference date|Date on which the infection or death occurred. If not known: reporting date|
|*m*|reporting date|Date on which the case was reported to the health authority|
||||
|**Languages**|||
|*en*|english||
|*de*|german/deutsch||

<br/>

## Timeseries plots

This plot shows the distribution of infections and deaths since the beginning of the pandemic. Both reporting date ('Meldedatum') and reference date ('Referenzdatum') are shown. The plot is updated daily.


![Timeseries en](https://raw.githubusercontent.com/masdot/cdp-corona-data-project/main/plots/rki/timeseries-cd-r-m.en.png)

![Timeseries de](https://raw.githubusercontent.com/masdot/cdp-corona-data-project/main/plots/rki/timeseries-cd-r-m.de.png)
