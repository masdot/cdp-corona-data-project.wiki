# Plots
This section of the documentation explains the plots and the data basis for them. 

<br/>


## Naming

Just like the CSV files, the plots are named according to a strict scheme.

<br/>

### Naming scheme:

```period-usedData(y1)-usedData(y2)-usedDates-usedDates(2)-Other.language.png```

**NOTICE:** *usedData(y2)* is not used in every plot. It shows the data plotted on a second y-axis.

<br/>

### Declarations:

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
|**Other (e.g. data cleaning)**|||
|*rw*|rolling window|Shows the specified data in a roling window. The number behind indicates the width of the window in days. (e.g. rw7 means 7 days)|
||||
|**Language**|||
|*en*|english||
|*de*|german/deutsch||

<br/>

### Examples:
```timeseries-c-d-r-m-rw14.de.png``` :
- Shows the entire time since the beginning of the pandemic.
- Shows cases and deaths on different y-axis.
- Uses as well the reference date as the reporting date.
- Shows the data in a roling window (width: 14 days).
- Language: German.

```timeseries-cd-r-m.en.png```
- Shows the entire time since the beginning of the pandemic.
- Shows cases and deaths on one y-axis.
- Uses as well the reference date as the reporting date.
- Language: English.

## Timeseries plots

This plot shows the distribution of infections and deaths since the beginning of the pandemic. Both reporting date ('Meldedatum') and reference date ('Referenzdatum') are shown. The plot is updated daily.


![Timeseries en](https://raw.githubusercontent.com/masdot/cdp-corona-data-project/main/plots/rki/timeseries-cd-r-m.en.png)

![Timeseries de](https://raw.githubusercontent.com/masdot/cdp-corona-data-project/main/plots/rki/timeseries-cd-r-m.de.png)

This plot shows the distribution of infections and deaths since the beginning of the pandemic. The reporting date ('Meldedatum') is shown with dots and the reference date ('Referenzdatum') is shown in an rolling window (width: 14 days). The plot is updated daily.

![Timeseries en](https://raw.githubusercontent.com/masdot/cdp-corona-data-project/main/plots/rki/timeseries-c-d-r-m-rw14.en.png)

![Timeseries de](https://raw.githubusercontent.com/masdot/cdp-corona-data-project/main/plots/rki/timeseries-c-d-r-m-rw14.de.png)