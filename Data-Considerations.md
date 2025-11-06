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
While checkbox fields appear as a single variable as presented in the REDCap data instrument pages, in data exports these will appear as binary variables for each level of the respective checkbox variable in the format of `variable_name___variable_level` where `variable_name___variable_level`==0 indicates the level of the checkbox variable has not been selected and `variable_name___variable_level`==1 indicates the level of the checkbox variable has been selected.
| Data Instrument | Variable / Field Name |
|---|---|
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Biological-Therapy-Follow-Up">Biological Therapy Follow Up</a> | `bio_change_type_f`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Demographics-and-Participant-Information">Demographics and Participant Information</a> | `current_pet_type`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Mannitol-Challenge-%26-Reversibility-Test">Mannitol Challenge & Reversibility Test</a> | `mannitol_fail_pause`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/SNOT-22">SNOT-22</a> | `snot_imp`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Breathomics">Breathomics</a> | `breath_occupation`

See example below for `breath_occupation` variable in the <a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Breathomics">Breathomics</a> data instrument.
| Variable / Field Name     | Field Label  | Field Type | Choices, Calculations, OR Slider Labels |
|---|---|---|---|
| breath_occupation         | Is the participant currently working in any of the following occupational roles / industries? | checkbox   | 1, Mechanic ; 2, Hairdresser ; 3, Laboratory technician ; 4, Nail salon ; 5, Painter / decorator ; 6, Baker ; 7, Home / industrial cleaner ; 8, Construction worker ; 9, Road worker ; 10, Exterminator / pest control ; 11, Petrol station worker ; 12, None of the above |

Variables included in data export:
* `breath_occupation___1`
* `breath_occupation___2`
* `breath_occupation___3`  
...
* `breath_occupation___12`

## Missing values
To minimise missing data entered onto the 3TR-ABC REDCap platform, data entry users can indicate variables are missing using a 'Missing Data Code' rather than leave the variable blank. Within the data exports Missing Data Codes will appear in variables as `UNK` (in raw data format) or `Unknown` (in label data format).

## Legacy variables
There are a number of variables within the REDCap data instruments marked as 'Legacy' variables within the variable name and/or label. Legacy variables exist in the 3TR-ABC clinical dataset for the purpose of storing previously collected data but are no longer in use for prospective data collection. A list of the legacy variables is provided below:
| Data Instrument | Variable / Field Name |
|---|---|
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Participant-Details">Participant Details</a> | `study_id_legacy`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_yn_legacy_ser`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_n_legacy_ser`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_not_legacy_ser`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_date_legacy_ser`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_time_legacy_ser`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_yn_legacy_pla1`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_n_legacy_pla1`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_not_legacy_pla1`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_date_legacy_pla1`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_time_legacy_pla1`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_yn_legacy_pla2`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_n_legacy_pla2`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_not_legacy_pla2`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_date_legacy_pla2`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood">Blood</a> | `bld_time_legacy_pla2`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood-Processing">Blood Processing</a> | `bld_local_wh`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood-Processing">Blood Processing</a> | `bld_local_buffycoat_rlt`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Blood-Processing">Blood Processing</a> | `bld_local_buffycoat`
<a href="https://github.com/kimonntotsis/3TR-ABC/wiki/Bronchoscopy-Processing">Bronchoscopy Processing</a> | `bal_low_supernat`




