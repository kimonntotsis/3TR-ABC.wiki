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
| exacerbation_1_arm_1 | Exacerbation Visit 1 (if available) |
| exacerbation_2_arm_1 | Exacerbation Visit 2 (if available) |
| exacerbation_3_arm_1 | Exacerbation Visit 3 (if available) |
| exacerbation_4_arm_1 | Exacerbation Visit 4 (if available) |
| exacerbation_5_arm_1 | Exacerbation Visit 5 (if available) |
| exacerbation_6_arm_1 | Exacerbation Visit 6 (if available) |
| unscheduled_arm_1 | For data instruments which are not visit-specific |

It is important to note that not all timepoints are available for each study arm. Please see table below:
| redcap_event_name | Dupilumab (Non-OCS) | Mepolizumab | Tezepelumab | Benralizumab | Dupilumab (OCS) | Asthma Controls | Healthy Controls |
| --- | --- | --- | --- | --- | --- | --- | --- |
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
| unscheduled_arm_1 | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |

<sup>**a**</sup> For the Dupilumab (Non-OCS) study arm, data will be available for Visit 5 and Visit 6 only at select European recruitment sites following the 3TR-ABC Master Protocol. UK recruitment sites are only completing up to Visit 4 in the Dupilumab (Non-OCS) study arm.