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

                                         |         |