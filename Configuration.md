# Overview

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

# Webcharts Settings

Many Webcharts appearance settings are set by default in the [defaultSettings.js file](https://github.com/RhoInc/ae-timelines/blob/master/src/default-settings.js). Defaults are as follows, and can be overwritten by the user: 

```javascript
  //Standard webcharts settings
    ,x: {column: 'wc_value'
        ,type: 'linear'
        ,label: null}
    ,y: {column: null // set to config.id_col
        ,type: 'ordinal'
        ,label: ''
        ,sort: 'earliest'
        ,behavior: 'flex'}
    ,marks: 
        [
            {type: 'line'
            ,per: null // set to [settings.id_col, settings.seq_col]
            ,tooltip: null // set with settings.term_col, settings.stdy_col, and settings.endy_col
            ,attributes:
                {'stroke-width': 5
                ,'stroke-opacity': .5}}
        ,
            {type: 'circle'
            ,per: null // set to [settings.id_col, settings.seq_col]
            ,tooltip: null // set with settings.term_col, settings.stdy_col, and settings.endy_col
            ,attributes:
                {'fill-opacity': .5
                ,'stroke-opacity': .5}}
        ]
    ,legend:
        {location: 'top'}
    ,y_behavior: 'flex'
    ,gridlines: 'y'
    ,no_text_size: false
    ,range_band: 15
    ,margin: {top: 50} // for second x-axis
    ,resizable: true

    x:{
        'column':null, // set using config.value_col
        'label':null, // set using config.start_value
        'type':'linear',
        'bin':25,
        'behavior':'flex',
        'format':'.1f'
    },
    y:{
        'label':'# of Observations',
        'type':'linear',
        'behavior': 'flex',
        'column':'',
        'domain':[0,null]
    },
    marks:[
        {
            'per':[], // set using config.value_col
            'type':'bar',
            'summarizeY':'count',
            'summarizeX':'mean',
            'attributes':{'fill-opacity':0.75}
        }
    ],
    aspect: 3
```