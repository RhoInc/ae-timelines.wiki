#Overview
ae-timelines is a JavaScript library, built using Webcharts ([1](https://github.com/RhoInc/Webcharts), [2](https://github.com/RhoInc/webcharts-wrapper-boilerplate)), that creates an interactive timeline showing when participants experienced Adverse Events in a clinical trial. The chart uses the [AdAM Adverse Event](http://www.cdisc.org/system/files/all/standard_category/application/pdf/adam_ae_final_v1.pdf) data standard by default, but can be customized to use any data set that is one record per adverse event. Full details about chart configuration are [here](Configuration).

Users can:
* See the AE timeline for an overview of adverse events
* See the number and percentage of participants displayed in the current view (updates with each user interaction)
* Change the input on the serious event filter, and see an updated chart
* Change the input on the severity/intensity filter, and see an updated chart
* Change the input on the subject identifier filter, and see an updated chart
* Sort subject IDs by the earliest occurring event or alphabetical/descending order, and see an updated chart
* Display metadata when hovering over a bar
* Click a participant to see a detailed view of their adverse events and the underlying data
* Navigate from the detailed view back to the main page
* Filter the histogram for selected criteria, and see an updated chart (optional)

#Typical Usage
A typical chart created with ae-timelines looks like this when it is first loaded: 

![Summary View](https://github.com/RhoInc/ae-timelines/wiki/img/summary.png)

Clicking on an individual participant id (a label on the y-axis) opens a participant view like this: 
![Detail View](https://github.com/RhoInc/ae-timelines/wiki/img/detail.png)

Assuming the data matches the AdAM standard, the code to initialize the chart looks like this: 

```javascript

var div = 'body';
var dataFile = 'ae_explorer.csv';
d3.csv(dataFile, function (data){
  var plot = aeTimelines(div, {}).init(data);
});
```

Many configurable settings are provide to facilitate different data formats and display customizations. Just provide a custom settings to overwrite the defaults, like this: 
```javascript

var settings = {
  legend: {
    order: ['MILD', 'MODERATE', 'SEVERE', 'NA'], //some severity marked as "NA"
    location:"right"
  },
  colors: ['green', '#ffff33', 'red', '#444'], //custom colors to handle NA
  stdy_col: 'AESTDY', //Overwrites default AdAM value
  endy_col: 'AEENDY', //Overwrites default AdAM value
  date_format:"%Y-%m-%d" //Overwrites default value
};

var div = 'body';
var dataFile = 'ae_explorer.csv';
d3.csv(dataFile, function (data){
  var plot = aeTimelines(div, settings).init(data);
});
```

Click [here](https://bl.ocks.org/jwildfire/raw/9865b8e7761f28a8a1557622d93ffbde/) to open an interactive version of the chart shown above. 

#Examples

- [Timeline using Sample Data](https://bl.ocks.org/jwildfire/raw/9865b8e7761f28a8a1557622d93ffbde/)
- [Timeline for ChartFoundry using React.js](https://bl.ocks.org/jwildfire/72a571f9296d188e16543c6484a4d76d)
