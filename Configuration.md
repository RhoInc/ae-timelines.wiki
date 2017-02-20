#Overview

The most straightforward way to customize the AE Timelines is by using a configuration object whose properties describe the chart's behavior and appearance. Since the AE Timelines is a Webcharts `chart` object, many default Webcharts settings are set in the [defaultSettings.js file](https://github.com/RhoInc/ae-timelines/blob/master/src/default-settings.js) as [described below](#Webcharts-Settings). Refer to the [Webcharts documentation](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) for more details on these settings. 

In addition to the standard Webcharts settings several custom settings not available in the base Webcharts library have been added to the AE Timelines to facilitate data mapping and other custom functionality. These custom settings are described in detail below. All defaults can be overwritten by users.

# config
`object`

an object whose properties describe the chart in its entirety, including axes, labels, marks to be drawn, etc

## config.id_col
`string`

field in the `data` object containing the unique ID for the participant

**default:** `'USUBJID'`





## config.seq_col
`string`

field in the `data` object containing the unique sequence number of the adverse event within all the scope of a single participant's events

**default:** `'AESEQ'`





## config.stdy_col
`string`

field in the `data` object containing the start day of the adverse event

**default:** `'ASTDY'`





## config.endy_col
`string`

field in the `data` object containing the end day of the adverse event

**default:** `'AENDY'`





## config.term_col
`string`

field in the `data` object containing the reported term of the adverse event

**default:** `'AETERM'`





## config.color:
`object`

an object which specifies a field with which to color each adverse event, a label for the field, the field's distinct values, and the colors to use



### color.value_col
`string`

field in the `data` object whose distinct values define a color scale

**default:** `AESEV`



### color.label
`string`

legend label

**default:** `'Severity/Intensity'`



### color.values
`array`

array of distinct values of `color.value_col`

**default:** `['MILD', 'MODERATE', 'SEVERE']`



### color.colors
`array`

array of colors corresponding to `color.values`

**default:** `['#66bd63', '#fdae61', '#d73027']`





## config.highlight:
`object`

an object which specifies a field with which to highlight certain adverse events, a label for the field, the value which designates events to highlight, a field which describes the event in more detail, and an object of attributes which describe the highlighted marks



### highlight.value_col
`string`

field in the `data` object with which to identify certain adverse events

**default:** `'AESER'`



### highlight.label
`string`

legend label

**default:** `'Serious Event'`



### highlight.value
`string`

value of `highlight.value_col` which designates events to highlight
**default:** `'Y'`



### highlight.detail_col
`string`

field in the `data` object which describes event in more detail

**default:** `null`



### highlight.attributes:
`object`

object which defines attributes of highlighted events

**default:** `{'stroke': 'black', 'stroke-width': '2', 'fill': 'none'}





## config.filters
`array`

array of objects defining categorical data filters to be included with the timelines

**default:** `null`



### filters[].value_col
`string`

field in the `data` object on which to filter; each value appears as a selection in the dropdown



### filters[].label
`string`

filter label





## config.details
`array`

array of objects specifying which field will appear in the details table

**default:** `null`



### details[].value_col
`string`

field in the `data` object to be shown in the details table



### details[].label
`string`

details table column header





## config.custom_marks
`array`

array of [Webcharts mark objects](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration#configmarks) to be plotted along with the default AE Timelines marks

**default:** `null`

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
| color         | colors        | Mark colors                           | ['#66bd63','#fdae61','#d73027']           | N         |
| highlight     |               | Mark highlighting settings            | object                                    | N         |
| highlight     | value_col     | Flag column                           | AESER                                     | Y*       |
| highlight     | label         | Flag column label                     | 'Serious Event'                           | Y*       |
| highlight     | value         | Flag column value                     | Y                                         | Y*       |
| highlight     | detail_col    | Detail column                         | No default                                | N         |
| filters       |               | Filters (array of objects**)          | AESER, AESEV, USUBJID                     | N         |
| details       |               | Details (array of objects**)          | AESEQ, ASTDY, AENDY, AETERM, AESEV, AESER | N         |
| custom_marks  |               | Webcharts marks (array of objects)    | No default                                | N         |
[* ] Required if `highlight` object is specified.

[**] Objects have two properties: `{value_col: '<column name>', label: '<column label>'}`.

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
| y.column            | _See details_                                                                                                                        | Synced to `settings.id_col`                                                                       |
| y.behavior          | 'flex'                                                                                                                               |                                                                                                                    |
| margin              | {"top":50}                                                                                                                           |                                                                                                                    |
| legend.location | 'top' | Position of legend in chart's containing element. |
| legend.mark         | 'line'                                                                                                                             |                                                                                                                    |
| legend.label        | _See details_                                                                                                                           | Synced to `settings.color.label`                                                                                                                   |
| marks[0].type       | 'line'                                                                                                                               | There are 2 sets of marks for each AE: a line (showing duration) and circles (showing start day)         |
| marks[0].per        | _See details_                                                                                                                        | Synced to the current values of [`settings.id_col`, `settings.seq_col`] to give one line per unique AE             |
| marks[0].attributes | {   'stroke-width': 5,   'stroke-opacity': .5  }                                                                                     |                                                                                                                    |
| marks[0].tooltip    | 'Reported Term: `nextSettings.term_col`\nStart Day: `nextSettings.stdy_col`\nStop Day: `nextSettings.endy_col`' | Tooltip uses synced settings values as shown                                                                       |
| marks[1].type       | 'circle'                                                                                                                             |                                                                                                                    |
| marks[1].per        | _See details_                                                                                                                        | Synced to [`settings.id_col`, `settings.seq_col`, 'wc_value'] to give one line per unique AE. |
| marks[1].tooltip    | 'Reported Term: `nextSettings.term_col`\nStart Day: `nextSettings.stdy_col`\nStop Day: `nextSettings.endy_col`' | Tooltip uses synced settings values as shown                                                                       |
| color_by            | _See details_                                                                                                                        | Synced to `settings.color.value_col` which dictates mark color.                        |
| colors              | _See details_                                                                                         | Synced to `settings.color.colors`, defaulting to green, sherbet, and red for mild, moderate, and severe AEs.                                                                                        |
| resizable           | true                                                                                                                                 |                                                                                                                    |
| y_behavior          | 'flex'                                                                                                                               |                                                                                                                    |
| gridlines           | 'y'                                                                                                                                  |                                                                                                                    |
| no_text_size        | false                                                                                                                                |                                                                                                                    |
| range_band          | 15                                                                                                                                   |                                                                                                                    |

## Overview Chart - Controls
Default controls. The filters are automatically populated using the custom data mappings defined above. 

| Control Type | Column/Setting       | Control Object                                                                                                             |
|--------------|----------------------|----------------------------------------------------------------------------------------------------------------------------|
| Setting      | y.sort               | {label: "Sort Subject IDs", type: "dropdown", option: "y.sort", values: ["earliest", "alphabetical-descending"], require: true} |
| Filter       | `settings.highlight.value_col`             | {label: `settings.highlight.label`, type: "subsetter"}                                                              |
| Filter       | `settings.color.value_col`            | {label: `settings.color.label`, type: "subsetter"}                                                 |
| Filter       | `settings.id_col`           | {label: "Subject Identifier", type: "subsetter"}                                                             |

## Details Chart - Settings
The timeline created in the details view is a standard Webchart, with settings as follows. 

| Parameter           | Default                                               | Details |
|---------------------|-------------------------------------------------------|---------|
| x.label             | ''                                                    |         |
| x.type              | 'linear'                                              |         |
| x.column            | 'wc_value'                                            |         |
| y.label             | ''                                                    |         |
| y.sort              | 'alphabetical-descending'                             |         |
| y.type              | 'ordinal'                                             |         |
| y.column            | _See Details_                                         |Synced to `settings.seq_col |
| marks[0].type       | 'line'                                                |         |
| marks[0].per        | _See details_                                           | Synced to `[settings.seq_col]` |
| marks[0].attributes | attributes:{'stroke-width': 5, 'stroke-opacity': .5 } |         |
| marks[1].type       | 'circle'                                              |         |
| marks[1].per        | _See details_                                           | Synced to current value of `[settings.seq_col, wc_value]` |
| color_by            | _See details_                                               | Synced to current value of `settings.color.value_col`         |
| colors              | _See details_          | Synced to `settings.color.colors`, defaulting to green, sherbet, and red for mild, moderate, and severe AEs.        |
| legend.mark         | 'line'                                              |         |
| legend.label        | _See details_                                            | Synced to `settings.color.label`        |
| transitions         | false                                                 |         |
| gridlines           | "y"                                                   |         |
| no_text_size        | false                                                 |         |
| range_band          | 30           