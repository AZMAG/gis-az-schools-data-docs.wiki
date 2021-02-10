### Schools Data Schema
| **Column Name** | **Definition &amp; Values** | **Data Type** |
| --- | --- | :---: |
| FiscalYear | Fiscal year of student count – i.e. 2019 | Short Integer |
| SchoolYear | School year of student count – i.e. 2018-2019 | Text, 9 |
| CountyEntityID | The registered county Entity ID number | Double |
| DistrictEntityID | The registered district or charter holder Entity ID number | Double |
| SchoolEntityID | The registered school Entity ID number | Double |
| EntityType | Entity Types see reference document for key | Short |
| EntityClass | Classification of Entity see reference document for key | Short |
| DistrictType | District Types see reference document for key | Short |
| SchoolType | School Types see reference document for key | Short |
| Model | Model see reference document for key | Short |
| SubGroup | Sub group see reference document for key | Short |
| Title1 | Sub group see reference document for key | Short |
| AchvProfile | Achievement profile or letter grades for each school | Text, 2 |
| FRL_PCT | Schools free and reduced lunch percentage | Double |
| Enrl_Female | Count of students who reported Female as their gender | Double
| Enrl_Male | Count of students who reported Male as their gender | Double
| Enrl_GenderTotal | Total count of registered students.  Total may be different from aggregated total due to student redactions.   | Double
| Enrl_White | Count includes only students who reported White as their sole race and did not report Hispanic/Latino ethnicity | Double
| Enrl_Hispanic | Count includes students of any race who identify as Hispanic or Latino | Double
| Enrl_Black | Count includes only students who reported African American as their sole race and did not report Hispanic/Latino ethnicity | Double
| Enrl_Asian | Count includes only students who reported Asian as their sole race and did not report Hispanic/Latino ethnicity | Double
| Enrl_NativeAmerican | Count includes only students who reported American Indian or Alaska Native as their sole race and did not report Hispanic/Latino ethnicity | Double
| Enrl_PacificIslander | Count includes only students who reported Native Hawaiian or Other Pacific Islander as their sole race and did not report Hispanic/Latino ethnicity | Double
| Enrl_Multiracial | Count includes any combination of two or more races and not Hispanic/Latino ethnicity | Double
| Enrl_RaceTotal | Total count of registered students.  Total may be different from aggregated total due to student redactions. | Double
| Enrl_PS | Count of registered preschoolers | Double
| Enrl_KG | Count of registered kindergarteners | Double
| Enrl_G1 | Count of registered 1st graders | Double
| Enrl_G2 | Count of registered 2nd graders | Double
| Enrl_G3 | Count of registered 3rd graders | Double
| Enrl_G4 | Count of registered 4th graders | Double
| Enrl_G5 | Count of registered 5th graders | Double
| Enrl_G6 | Count of registered 6th graders | Double
| Enrl_G7 | Count of registered 7th graders | Double
| Enrl_G8 | Count of registered 8th graders | Double
| Enrl_UE | Count of ungraded elementary (valid only for KG age students receiving group B SPED services) | Double
| Enrl_G9 | Count of registered 9th graders | Double
| Enrl_G10 | Count of registered 10th graders | Double
| Enrl_G11 | Count of registered 11th graders | Double
| Enrl_G12 | Count of registered 12th graders | Double
| Enrl_GradeTotal | Total count of registered students.  Total may be different from aggregated total due to student redactions. | Double
| No_Graduated_4yr | Number of students graduated in 4 years | Double
| No_In_Cohort_4yr | Number of students in the graduating cohort in 4 years | Double
| Graduated_PCT_4yr | Percent of students graduated in 4 years | Double
| No_Graduated_5yr | Number of students graduated in 5 years | Double
| No_In_Cohort_5yr | Number of students in the graduating cohort in 5 years | Double
| Graduated_PCT_5yr | Percent of students graduated in 5 years | Double
| DropOut_PCT | Percent of students who have dropped out of schools | Double