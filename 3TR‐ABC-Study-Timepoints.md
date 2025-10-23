This page of the Wiki provides an overview of how the 3TR-ABC study timepoints i.e. visits appear in the clinical dataset.

Within the clinical dataset, the variable for timepoint is `redcap_event_name` as defined below:
| redcap_event_name | timepoint |
| --- | --- |
| visit_1_arm_1 | Visit 1 |
| visit_2_arm_1 | Visit 2 |
| visit_3_arm_1 | Visit 3 |
| visit_4_arm_1 | Visit 4 |
| visit_5_arm_1 | Visit 5 |
| visit_6_arm_1 | Visit 6 |
| exacerbation_1_arm_1 | Exacerbation 1; if optional visit performed |
| exacerbation_2_arm_1 | Exacerbation 2; if optional visit performed |
| exacerbation_3_arm_1 | Exacerbation 3; if optional visit performed |
| exacerbation_4_arm_1 | Exacerbation 4; if optional visit performed |
| exacerbation_5_arm_1 | Exacerbation 5; if optional visit performed |
| exacerbation_6_arm_1 | Exacerbation 6; if optional visit performed |
| end_of_treatment_arm_1 | End of Treatment; used for retroactively migrating data from the ‘new’ baseline visit to the previous biologic arm for treatment switchers within the 3TR-ABC study and for final home monitoring data uploads for any participant withdrawals between research visits |
| unscheduled_arm_1 | Unscheduled; for data instruments which are not visit-specific |

It is important to note that not all timepoints are available for each study arm. Please see table below:
| redcap_event_name | DUP_nOCS | MEP | TEZ | BEN | DUP_OCS | COM | COH |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| visit_1_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| visit_2_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ | 
| visit_3_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| visit_4_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| visit_5_arm_1 | ✔<sup>**a**</sup> | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| visit_6_arm_1 | ✔<sup>**a**</sup> | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| exacerbation_1_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| exacerbation_2_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| exacerbation_3_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| exacerbation_4_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| exacerbation_5_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| exacerbation_6_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| end_of_treatment_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ❌ | ❌ |
| unscheduled_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |

<sup>**a**</sup> For the DUP_nOCS study arm, data will be available for Visit 5 and Visit 6 only at select European recruitment sites following the 3TR-ABC Master Protocol. UK recruitment sites are only completing up to Visit 4 in the DUP_nOCS study arm.