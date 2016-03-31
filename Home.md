#Overview
se-ae-timelines is a javascript library built using [Webcharts](https://github.com/RhoInc/Webcharts) that creates an interactive timeline showing when participants had Adverse Events in Clinical trials. The chart uses the [AdAM Adverse Event](http://www.cdisc.org/system/files/all/standard_category/application/pdf/adam_ae_final_v1.pdf) data standard by default, but can be customized to use any data set that is one record per adverse event. Full details about chart configuration are [here](/Configuration).

#Typical Usage
A typical chart created with se-ae-timelines looks like this when it is first loaded: 

![Summary View](https://github.com/RhoInc/se-ae-timelines/wiki/img/summary.png)

Clicking on an individual participant id (a label on the y-axis) opens a participant view like this: 
![Detail View](https://github.com/RhoInc/se-ae-timelines/wiki/img/detail.png)

The code to initialize the chart looks like this: 

```javascript

var div = 'body';
var settings = {
        legend: {
            order: ['MILD', 'MODERATE', 'SEVERE', 'NA'],
            location:"right"
        },
        colors: ['green', '#ffff33', 'red', '#444'],
        stdy_col: 'AESTDY', //Overwrites default AdAM value
        endy_col: 'AEENDY', //Overwrites default AdAM value
        date_format:"%Y-%m-%d" //Overwrites default value
    };

    var dataFile = 'ae_explorer.csv';
    d3.csv(dataFile, function (data){
        var plot = aeTimelines(div, settings).init(data);
    });
```

Click [here]() to open an interactive version of the chart shown here. 

#Examples

- [coming soon]()

