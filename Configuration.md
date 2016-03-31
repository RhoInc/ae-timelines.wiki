# Custom Settings
The following custom settings (not included in webcharts) have been added to the AE timeline chart. These settings serve as default data mappings from the AdAM Adverse Event data standard to webcharts configuration, but can be overwritten by the user when initializing a chart. 

## id_col: 'USUBJID',
##seq_col: 'AESEQ',
##soc_col: 'AEBODSYS',
##term_col: 'AETERM',
##stdy_col: 'ASTDY',
##endy_col: 'AENDY',
##sev_col: 'AESEV',
##rel_col: 'AEREL',

#Webcharts Settings 

The following webcharts settings are provided by default, but can be overwritten by the user when initializing the chart. 

##x:{
"label":null,
"type":"linear",
"column":'wc_value'
},

##y:{
"label": '', 
"sort":"earliest",
"type":"ordinal",
"column":"USUBJID", 
"behavior": 'flex'
},

##"margin": {"top": 50},

## "legend":{
"mark":"circle", 
"label": 'Severity'
},
## "marks":[
{
"type":"line",
"per":["USUBJID", "AESEQ"], 
"attributes":{'stroke-width': 5, 'stroke-opacity': .8 },
"tooltip": 'System Organ Class: [AEBODSYS]\nPreferred Term: [AETERM]\nStart Day: [ASTDY]\nStop Day: [AENDY]'
},
{
"type":"circle",
"per":["USUBJID", "AESEQ", "wc_value"], 
"tooltip": 'System Organ Class: [AEBODSYS]\nPreferred Term: [AETERM]\nStart Day: [ASTDY]\nStop Day: [AENDY]'
}
],
##"color_by": "AESEV",
##"colors": ['#66bd63', '#fdae61', '#d73027', '#6e016b'],
##"date_format":"%m/%d/%y",
##"resizable":true,
##"max_width":1000,
##"y_behavior": 'flex',
##"gridlines":"y",
##"no_text_size":false,
##"range_band":15,


# Controls
Default controls. Additional controls can be added by ... 


##    {label: "Severity", type: "subsetter", value_col: "AESEV", multiple: true},
##   {label: "AEBODSYS", type: "subsetter", value_col: "AEBODSYS"},
##    {label: "Subject ID", type: "subsetter", value_col: "USUBJID"},
##    {label: "Related to Treatment", type: "subsetter", value_col: "AEREL"},
##   {label: "Sort Ptcpts", type: "dropdown", option: "y.sort", values: ["earliest", "alphabetical-descending"], require: true}

