# Data Guidelines

AE Timelines is initialized with JSON data files that match the format created by [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md). The chart expects an [ADaM data structure](https://www.cdisc.org/system/files/members/standard/foundational/adam/ADaM_OCCDS_v1.0.pdf) by default, but can be customized to work with any dataset that contains one row per participant per event and includes the required columns specified below.

# Data Specification for Default Chart

The following columns are expected in a data file used to create an instance of AE Timelines.

| Settings Variable   | Description                 | Default | Required? |
|:--------------------|:----------------------------|:--------|:----------|
| id_col              | Unique Subject Identifier   | USUBJID | Y         |
| seq_col             | Sequence Number             | AESEQ   | Y         |
| stdy_col            | Analysis Start Relative Day | ASTDY   | Y         |
| endy_col            | Analysis End Relative Day   | AENDY   | Y         |
| term_col            | Reported Term               | AETERM  | Y         |
| color.value_col     | Severity/Intensity          | AESEV   | Y** \* **   |
| highlight.value_col | Serious Event               | AESER   |           |
**\*** a coloring variable of some sort is required but it does not have to be AESEV

No customization is needed to initialize a chart when the `data` object contains all default variables above.
Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `aeTimelines('body', {}).init(data)`.