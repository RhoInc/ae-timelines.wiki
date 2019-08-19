# aeTimelines(element, settings)
a factory to create a custom [Webcharts chart](https://github.com/RhoInc/Webcharts/wiki/Chart) object

**returns:** [`chart`](https://github.com/RhoInc/Webcharts/wiki/Chart)

| Param | Type | Description |
| --- | --- | --- |
| element | `string` | CSS selector identifying the element in which to create the chart |
| settings| `object` | settings object specifying options for how the chart is to appear and behave. Options defined here overwrite default values; see [Configuration](Configuration) |

# Events

## participantsSelected

The custom `participantsSelected` event is dispatched to the overall chart wrapper (`chart.wrap`) whenever the details for a given participant are viewed (or cleared) by clicking on the y-axis labels in the chart. The event has a custom `data` property holding an array with the selected ID when a new participant is selected (`["123-456-7"]`) or an empty array when participant details are cleared. 
