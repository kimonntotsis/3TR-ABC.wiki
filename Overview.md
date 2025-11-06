This page provides on overview of the REDCap data instrument pages within the Wiki.  

## Summary of Columns
Within each Data Instrument Wiki page the following columns will appear:
### Variable / Field Name
This is the raw format used for each variable within the 3TR-ABC clinical dataset and will be the column headings in any data exports from the 3TR-ABC REDCap platform.  

### Field Label
This is the label format used for each variable within the 3TR-ABC clinical dataset and provides more context for each variable name.  

### Field Type
The following field types are used within the 3TR-ABC REDCap platform:  
* calc - These variables are automatic calculations within REDCap that use other REDCap variables e.g. `acq_mean` (ACQ-5 Average Score)
* checkbox - These are categorical variables where more than one category can be selected e.g. `snot_imp` (5 most important items in SNOT-22)
* dropdown / radio - These are categorical variables where only option can be selected e.g. `sex` (Participant sex); `n_brush_biop` (Number of brush biopsies collected)
* notes - These are free-text variables typically used for string data where more information is required e.g. providing 'other' details e.g. `co_morb_cardiovas_type` (Other cardiovascular disease - Specify)
* slider - These are numerical variables on fixed scale e.g. `eq5d5l_6` (EQ-5D-5L health state (0 - 100))
* text - These are free-text variables typically used for brief string variables e.g. `study_id` (3TR-ABC participant ID), dates e.g. `visit_date_start` (Visit start date) or continuous numerical data e.g. `height` (Participant height)
* yesno - These are binary variables where values represent Yes and No e.g. `prev_biologic_yn` (Has the participant previously been on biological treatment for their asthma?).  

### Choices, Calculations or Slider Labels
* For checkbox, dropdown, radio, and yesno variables: This will provide the raw and label values for each variable level.
* For calc variables: This will provide the calculation used to generate values for the variable
* For slider variables: This will provide the minimum, intermediate and maximum raw values and associated labels for the variable.

### Text Validation Min
For text variables containing dates or numerical data, this will be the lowest permitted value.  

### Text Validation Max
For text variables containing dates or numerical data, this will be the highest permitted value.  

### DUP_nOCS to COH
These columns indicate if the variable is available within the database for each individual study arm.  
✔ Variable available in the study arm database.  
❌ Variable unavailable in the study arm database.
### Study Arm Total
This column provides the total number of study arms which have the variable available in their respective databases (maximum value of 7).
