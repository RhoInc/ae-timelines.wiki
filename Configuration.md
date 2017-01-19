# Chart Settings
## Overview Chart - Custom Data Mappings
Several custom settings that are not available in the base Webcharts library have been added to the AE timelines chart to facilitate data mapping. Default values are provided to map data from the ADaM Adverse Event data standard to the Webcharts configuration object. The defaults can be overwritten to use other data standards by the user when initializing a chart.

| setting       | sub-setting   | Description                           | Default                                   | Required? |
|---------------|---------------|---------------------------------------|-------------------------------------------|-----------|
| id_col        |               | Unique subject identifier             | USUBJID                                   | Y         |
| seq_col       |               | Adverse event sequence number         | AESEQ                                     | Y         |
| stdy_col      |               | Study day of adverse event start      | ASTDY                                     | Y         |
| endy_col      |               | Study day of adverse event end        | AENDY                                     | Y         |
| term_col      |               | Reported term                         | AETERM                                    | Y         |
| color         |               | Mark coloring settings                | object                                    | Y         |
| color         | value_col     | Column                                | AESEV                                     | Y         |
| color         | label         | Legend label                          | 'Severity/Intensity'                      | Y         |
| color         | values        | Legend order                          | ['MILD','MODERATE','SEVERE']              | N         |
| highlight     |               | Mark highlighting settings            | object                                    | N         |
| highlight     | value_col     | Flag column                           | AESER                                     | Y-*       |
| highlight     | label         | Flag column label                     | 'Serious Event'                           | Y-*       |
| highlight     | value         | Flag column value                     | Y                                         | Y-*       |
| highlight     | detail_col    | Detail column                         | No default                                | N         |
| filters       |               | Filters (array of objects-**)          | AESER, AESEV, USUBJID                     | N         |
| details       |               | Details (array of objects-**)          | AESEQ, ASTDY, AENDY, AETERM, AESEV, AESER | N         |
| custom_marks  |               | Webcharts marks (array of objects)    | No default                                | N         |
-* Required if `highlight` object is specified.
-** Objects have two properties: `{value_col: '<column name>', label: '<column label>'}`.

## Overview Chart - Webcharts Settings 

The following Webcharts settings are provided by default, but can be overwritten by the user when initializing the chart. Additional documentation for each setting is available in the [Webcharts wiki](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) 

| Parameter           | Default                                                                                                                              | Details                                                                                                            |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| x.label             | null                                                                                                                                 |                                                                                                                    |
| x.type              | 'linear'                                                                                                                             |                                                                                                                    |
| x.column            | 'wc_value'                                                                                                                           | wc_value is created in the 'init' callback using the `lengthenRaw()` utility function                              |
| y.label             | null                                                                                                                                 |                                                                                                                    |
| y.sort              | 'earliest'                                                                                                                           |                                                                                                                    |
| y.type              | 'ordinal'                                                                                                                            |                                                                                                                    |
| y.column            | _See details_                                                                                                                        | Synced to current value of `settings.id_col`                                                                       |
| y.behavior          | 'flex'                                                                                                                               |                                                                                                                    |
| margin              | {"top":50}                                                                                                                           |                                                                                                                    |
| legend.mark         | "line"                                                                                                                             |                                                                                                                    |
| legend.label        | "severity"                                                                                                                           |                                                                                                                    |
| marks[0].type       | "line"                                                                                                                               | There are 2 sets of marks for each AE: a line (showing duration) and circles (showing start and stop date)         |
| marks[0].per        | _See details_                                                                                                                        | Synced to the current values of [`settings.id_col`, `settings.seq_col`] to give one line per unique AE             |
| marks[0].attributes | {   'stroke-width': 5,   'stroke-opacity': .8  }                                                                                     |                                                                                                                    |
| marks[0].tooltip    | 'System Organ Class: `settings.soc_col`\nPreferred Term: `settings.term_col`\nStart Day: `settings.stdy`\nStop Day: `settings.endy`' | Tooltip uses synced settings values as shown                                                                       |
| marks[1].type       | "circle"                                                                                                                             |                                                                                                                    |
| marks[1].per        | _See details_                                                                                                                        | Synced to the current values of [`settings.id_col`, `settings.seq_col`,'wc_value'] to give one line per unique AE. |
| marks[1].tooltip    | 'System Organ Class: `settings.soc_col`\nPreferred Term: `settings.term_col`\nStart Day: `settings.stdy`\nStop Day: `settings.endy`' | Tooltip uses synced settings values as shown                                                                       |
| color_by            | _See details_                                                                                                                        | Synced to current values of `settings.sev_col` so that all marks are colored by AE severity                        |
| colors              | ['#66bd63', '#fdae61', '#d73027', '#6e016b']                                                                                         | [Red, Orange, Yellow, Green]                                                                                       |
| date_format         | "%m/%d/%y"                                                                                                                           |                                                                                                                    |
| resizable           | true                                                                                                                                 |                                                                                                                    |
| max_width           | 1000                                                                                                                                 |                                                                                                                    |
| y_behavior          | 'flex'                                                                                                                               |                                                                                                                    |
| gridlines           | "y"                                                                                                                                  |                                                                                                                    |
| no_text_size        | false                                                                                                                                |                                                                                                                    |
| range_band          | 15                                                                                                                                   |                                                                                                                    |
## Overview Chart - Controls
Default controls. The filters are automatically populated using the custom data mappings defined above. 


| Control Type | Column/Setting       | Control Object                                                                                                             |
|--------------|----------------------|----------------------------------------------------------------------------------------------------------------------------|
| Setting      | y.sort               | {label: "Sort Ptcpts", type: "dropdown", option: "y.sort", values: ["earliest", "alphabetical-descending"], require: true} |
| Filter       | `settings.sev_col`             | {label: "AEBODSYS", type: "subsetter"}                                                              |
| Filter       | `settings.id_col`           | {label: "Subject ID", type: "subsetter"}                                                             |
| Filter       | `settings.rel_col` | {label: "Related to Treatment", type: "subsetter"}                                                     |
| Filter       | `settings.sev_col`            | {label: "Severity", type: "subsetter",  multiple: true}                                                 |

## Details Chart - Settings

The timeline created in the details view is a standard webchart, with settings as follows. 

| Parameter           | Default                                               | Details |
|---------------------|-------------------------------------------------------|---------|
| x.label             | ''                                                    |         |
| x.type              | 'linear'                                              |         |
| x.column            | 'wc_value'                                            |         |
| y.label             | ''                                                    |         |
| y.sort              | 'alphabetical-descending'                             |         |
| y.type              | 'ordinal'                                             |         |
| y.column            | _See Details_                                         |Synced to current value of `settings.seq_col |
| marks[0].type       | 'line'                                                |         |
| marks[0].per        | _See details_                                           | Synced to current value of `[settings.seq_col]` |
| marks[0].attributes | attributes:{'stroke-width': 5, 'stroke-opacity': .8 } |         |
| marks[1].type       | 'circle'                                              |         |
| marks[1].per        | _See details_                                           | Synced to current value of `[settings.seq_col, wc_value]` |
| color_by            | _See details_                                               |Synced to current value of `settings.sev_col`         |
| colors              | ['#66bd63', '#fdae61', '#d73027', '#6e016b']          |         |
| legend.mark         | 'circle'                                              |         |
| legend.label        | 'severity'                                            |         |
| legend.date_format  | '%d%b%Y:%X'                                           |         |
| transitions         | false                                                 |         |
| max_width           | 1000                                                  |         |
| gridlines           | "y"                                                   |         |
| no_text_size        | false                                                 |         |
| range_band          | 28           