This page of the Wiki provides some considerations to be aware of when handling the 3TR-ABC clinical dataset.

## REDCap system variables
Within any data export from the 3TR-ABC REDCap platform, there will be several REDCap system variables included:
* `redcap_event_name` - This variable denotes which study timepoint the data row relates to. See <a href="https://github.com/kimonntotsis/3TR-ABC/wiki/3TR%E2%80%90ABC-Study-Timepoints">3TR-ABC Study Timepoints</a> for further information.
* `redcap_data_access_group` - This variable  denotes which recruitment site the data row relates to. See <a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Recruitment-Site-Abbreviations">Recruitment Site Abbreviations</a> for further information.

For repeatable REDCap data instruments specifically e.g. Medication Log there are two additional REDCap system variables:
* `redcap_repeat_instrument` - This is raw value for the data instrument name.
* `redcap_repeat_instance` - This is the row number for the data instrument starting at 1 and increasing by 1 for each subsequent data row. Please note that where a data instrument appears at multiple `redcap_event_name` (or study timepoints), `redcap_repeat_instance` numbering will start at 1 for each separate value of `redcap_event_name`.  
To see which REDCap data instruments are designed as repeatable data instruments please see <a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Data-Instrument-by-Timepoint-Mapping">Data Instruments by Timepoint Mapping</a> for further information.

## Checkbox fields

## Missing values
## Legacy fields