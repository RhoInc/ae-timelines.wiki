# Data Guidelines
Adverse event timelines are initialized using json data files matching the format created by [d3.csv()](https://github.com/mbostock/d3/wiki/CSV). The chart is configured to use the AdAM Adverse Event data standard by default, but can be customized to work with any data set contains one row per adverse event, and includes the required columns shown below. 

| Variable                 | Description                                       | settings variable | default  | required? |
|--------------------------|---------------------------------------------------|-------------------|----------|-----------|
| Participant ID           | Unique participant identifier                     | id_col            | USUBJID  | Y         |
| Adverse Event ID         | Unique sequence identifier for each adverse event | seq_col           | AESEQ    | Y         |
| System Organ Class       | High level classification by system organ class   | soc_col           | AEBODSYS | Y         |
| Preferred Term           | Low level classification by preferred term        | term_col          | AETERM   | Y         |
| Start Day                | Study day of adverse event start (integer)        | stdy_col          | ASTDY    | Y         |
| End Day                  | Study day of adverse event end(integer)           | endy_col          | AENDY    | Y         |
| Severity                 | Adverse event severity                            | sev_col           | AESEV    | Y         |
| Relatedness to treatment | Adverse event relatedness to treatment            | rel_col           | AEREL    | Y         |

# Chart Settings
## Overview Chart - Custom Settings
The following custom settings and not included in webcharts, but have been added to the AE timeline chart to facilitate data mapping and other custom behavior. Default values are provided to map data from the AdAM Adverse Event data standard to the webcharts configuration object. These defaults can be overwritten  to use other data standards by the user when initializing a chart.

### id_col 
`string` _required_

A data column providing a unique participant identifier. Rows are grouped by ID in the summary view, and a summary of all values for an ID is provided in the details view. 

**default:** 'USUBJID'

###seq_col

`string` _required_

A data column providing a unique identifier for each adverse event. 

**default:** 'AESEQ'

###soc_col

`string` _required_

A data column defining the system organ class for the adverse event - used as the data source for an interactive filter and shown in the listing on the details view.

**default:** 'AEBODSYS'

###term_col

`string` _required_

A data column defining the preferred term for the adverse event - shown in the listing on the details view.

**default:** 'AETERM'

###stdy_col

`text` _required_

A data column defining the start date for the adverse event.

**default:**  'ASTDY' (in the %m/%d/%y format)

###endy_col

`text` _required_

A data column defining the end date for the adverse event.

**default:**  'AENDY' (in the %m/%d/%y format)

###sev_col

`string` _required_

A data column defining the severity of the adverse event - used as the data source for an interactive filter.

**default:** 'AESEV'

###rel_col

`string` _required_

A data column defining whether the adverse event was related to treatment - used as the data source for an interactive filter.

**default:** 'AEREL'

## Overview Chart - Webcharts Settings 

The following webcharts settings are provided by default, but can be overwritten by the user when initializing the chart. Additional documentation for each setting is available in the [webcharts wiki](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) 

| Parameter           | default                                                                                           | details                                                                                                    |
|---------------------|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| x.label             | null                                                                                              |                                                                                                            |
| x.type              | 'linear'                                                                                          |                                                                                                            |
| x.column            | 'wc_value'                                                                                        | wc_value is created in the 'init' callback using the `lengthenRaw()` utility function                      |
| y.label             | null                                                                                              |                                                                                                            |
| y.sort              | 'earliest'                                                                                        |                                                                                                            |
| y.type              | 'ordinal'                                                                                         |                                                                                                            |
| y.column            | 'USUBJID'                                                                                         |                                                                                                            |
| y.behavior          | 'flex'                                                                                            |                                                                                                            |
| margin              | {"top":50}                                                                                        |                                                                                                            |
| legend.mark         | "circle"                                                                                          |                                                                                                            |
| legend.label        | "severity"                                                                                        |                                                                                                            |
| marks[0].type       | "line"                                                                                            | There are 2 sets of marks for each AE: a line (showing duration) and circles (showing start and stop date) |
| marks[0].per        | ["USUBJID","AESEQ"]                                                                               | One line per unique AE                                                                                     |
| marks[0].attributes | {   'stroke-width': 5,   'stroke-opacity': .8  }                                                  |                                                                                                            |
| marks[0].tooltip    | 'System Organ Class: [AEBODSYS]\nPreferred Term: [AETERM]\nStart Day: [ASTDY]\nStop Day: [AENDY]' |                                                                                                            |
| marks[1].type       | "circle"                                                                                          |                                                                                                            |
| marks[1].per        | ["USUBJID", "AESEQ", "wc_value"]                                                                  | One line per endpoint per unique AE                                                                        |
| marks[1].tooltip    | 'System Organ Class: [AEBODSYS]\nPreferred Term: [AETERM]\nStart Day: [ASTDY]\nStop Day: [AENDY]' |                                                                                                            |
| color_by            | 'AESEV'                                                                                           | All marks are colored by AE severity                                                                       |
| colors              | ['#66bd63', '#fdae61', '#d73027', '#6e016b']                                                      | [Red, Orange, Yellow, Green]                                                                               |
| date_format         | "%m/%d/%y"                                                                                        |                                                                                                            |
| resizable           | true                                                                                              |                                                                                                            |
| max_width           | 1000                                                                                              |                                                                                                            |
| y_behavior          | 'flex'                                                                                            |                                                                                                            |
| gridlines           | "y"                                                                                               |                                                                                                            |
| no_text_size        | false                                                                                             |                                                                                                            |
| range_band          | 15                                                                                                |                                                                                                            |

## Overview Chart - Controls
Default controls. Additional controls can be added by the user. 


| Control Type | Column/Setting       | Control Object                                                                                                             |
|--------------|----------------------|----------------------------------------------------------------------------------------------------------------------------|
| Setting      | y.sort               | {label: "Sort Ptcpts", type: "dropdown", option: "y.sort", values: ["earliest", "alphabetical-descending"], require: true} |
| Filter       | AEBODSYS             | {label: "AEBODSYS", type: "subsetter", value_col: "AEBODSYS"}                                                              |
| Filter       | Subject ID           | {label: "Subject ID", type: "subsetter", value_col: "USUBJID"}                                                             |
| Filter       | Related to Treatment | {label: "Related to Treatment", type: "subsetter", value_col: "AEREL"}                                                     |
| Filter       | Severity             | {label: "Severity", type: "subsetter", value_col: "AESEV", multiple: true}                                                 |

## Details Chart - Settings

The timeline created in the details view is a standard webchart, with settings as follows. 

| Parameter           | default                                               | details |
|---------------------|-------------------------------------------------------|---------|
| x.label             | ''                                                    |         |
| x.type              | 'linear'                                              |         |
| x.column            | 'wc_value'                                            |         |
| y.label             | ''                                                    |         |
| y.sort              | 'alphabetical-descending'                             |         |
| y.type              | 'ordinal'                                             |         |
| y.column            | 'AESEQ'                                               |         |
| marks[0].type       | 'line'                                                |         |
| marks[0].per        | ["AESEQ"]                                             |         |
| marks[0].attributes | attributes:{'stroke-width': 5, 'stroke-opacity': .8 } |         |
| marks[1].type       | 'circle'                                              |         |
| marks[1].per        | [ "AESEQ", "wc_value"]                                |         |
| color_by            | "AESEV"                                               |         |
| colors              | ['#66bd63', '#fdae61', '#d73027', '#6e016b']          |         |
| legend.mark         | 'circle'                                              |         |
| legend.label        | 'severity'                                            |         |
| legend.date_format  | '%d%b%Y:%X'                                           |         |
| transitions         | false                                                 |         |
| max_width           | 1000                                                  |         |
| gridlines           | "y"                                                   |         |
| no_text_size        | false                                                 |         |
| range_band          | 28                                                    |         |