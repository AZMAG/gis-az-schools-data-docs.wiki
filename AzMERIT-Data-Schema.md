<div class="row">
  <div class="column">
    <img src="./images/MAG-logo1.png" width="200">
    <img src="./images/arizona-edu-logo.png" width="200">
  </div>
</div>

## AzMERIT or AzM2 Data Schema

### Tags
` table, data, assessment results, AzMERIT, AzM2, MSSA, SAT, ACT, statewide assessment, schools, learning sites, public schools, charter schools, middle school, elementary school, grade school, high school, Arizona Department of Education, ADE, AZ, Arizona`

### Summary
The data are created to serve as base information for use in GIS systems for a variety of planning and analysis purposes. These data do not represent a legal record.

### Description
This file includes the combined students performance results from the administrations of the AzMERIT statewide assessment, the Multi-State Alternative Assessment (MSAA) alternative statewide assessment, the state administration of the ACT assessment for those schools using it as their state assessment, and the state administration of the SAT assessment for those schools using it as their state assessment. This file contains reports of the percentage of Arizona public school students who passed the statewide assessments and the percentage at each performance level. The report includes percentages for Arizona public schools, districts and charter holders, county, and statewide results.

AzMERIT is Arizona’s statewide achievement test. Arizona public school students in Grades 3 through high school take AzMERIT. Students in Grades 3 through 8 take an assessment in English Language Arts (ELA) and Math at their grade level. Students taking high school level English and Math take End-of-Course assessments that test their proficiency in these subjects.

The Menu of Assessments is a menu of optional assessments a school can choose to offer to its students in Grade 11 in place of the AzMERIT statewide achievement test. 

MSAA is Arizona’s alternate statewide achievement test for eligible students with significant cognitive disabilities. The MSAA alternate assessment is based on alternate achievement standards (AA-AAS) for students with the most significant cognitive disabilities. Eligible Arizona public school students take the MSAA Alternate Assessments for ELA and Mathematics in Grades 3 through 8 and Grade 11.

For more information, including technical reports, on AzMERIT and the Menu of Assessments, please visit the website of the Arizona Department of Education assessment division:
https://www.azed.gov/assessment/

Valid test results were included for students with an enrollment in an Arizona public school on the first date of the Fall or Spring enrollment test windows. Results are counted at the school in which a student was administered the assessment. If a student took the same assessment in both the Fall and the Spring test window, only the higher of the two scores is included. If a student took a different assessment in the Fall and the Spring test windows, both scores are included. The source of the subgroup and ethnicity data is the Arizona Education Data Standards (AzEDS), which is reported by Districts and Charter Holders to the Arizona Department of Education. 

When a group in this report has 10 or fewer students, showing the achievement information may risk an individual student’s anonymity. In these cases, we do not report any achievement results for that group, and you will see the (“*” or -1) symbol instead. Likewise, when all students in a group score at the same performance level, reporting “100%” or “0%” would violate each student’s anonymity. To protect students' anonymity, we report the percent passing as (">98%" or 99) if either 99% or 100% of students in a group pass and we do not report the breakdown for each performance level. Likewise, we report the percent passing as ("<2%" or 1) if either 1% or 0% of students in a group pass, and we do not report the breakdown for each performance level. 

In addition, rounding the percentages allows us to offer additional anonymity while still providing the most accurate data. Because of this, percentages of the performance levels may not total to 100% or precisely equal the percentage passing. 

This data set features historical data from the 2015-2021 school year to the present. 

### Credits
Arizona Department of Education (ADE) and Maricopa Association of Governments (MAG)

### Use Limitations
Data may be used only by the licensee and only for the non-commercial purposes stated in such licensee's request. Data is provided on an "as is" basis, with no warranties, express or implied, including, but not limited to, any warranties of accuracy, merchantability or fitness for a particular purpose. The licensee shall be solely responsible, and MAG shall have no liability, for the accuracy, selection, installation, use, efficiency and suitability of any data or documentation provided to licensee by MAG. In no event shall MAG be liable to the licensee for any damages arising from or related to any use or loss of the data. The licensee is advised to use the data with caution and to independently verify accuracy. For information regarding commercial use of the data, see Arizona Revised Statutes section 39-121.03.

### Data Schema
| **ADE Column Name**  | **MAG Column Name** | **Definition &amp; Values** | **Data Type** |
|----------------|---------------|---------------------|:---------:|
| -                | FiscalYear      | Fiscal year of student count – i.e. 2019 | Short |
| -                | SchoolYear      | School year of student count – i.e. 2018-2019 | Text, 9 |
| -                | EntityID        | The unique identifying number given to the registered LEA, District, Charter Holder, or School. <ul><li>EntityID = DistrictEntityID when SchoolEntityID is null</li><li>EntityID = SchoolEntityID when SchoolEntityID is not null</li></ul> | Double    |
| -                | CountyEntityID | <div>The registered county Entity ID number</div> [County EntityID](County-EntityID-Data-Dictionary) | Double |
| -                | DistrictEntityID | The registered district or charter holder Entity ID number | Double |
| -                | SchoolEntityID | The registered school Entity ID number | Double |
| Charter | CharterSchool | State, County, District, School |  | Text, 1 |
| - | EntityClass | State, County, District, School | Classification of Entity<ul><li>All</li><li>Public</li><li>Charter</li><li>Alternative</li><li>Private</li><li>BIA</li></ul> | Text, 25 |
| - | EntityType | State, County, District, School | Entity Types<ul><li>State</li><li>County</li><li>District</li><li>School</li></ul> | Text, 25 |
| - | ContentArea | State, County, District, School |  | Short Integer |
| Subject | ContentAreaDef | State, County, District, School |  | Text, 4 |
| Test Level | TestLevel | State, County, District, School |  | Text, 50 |
| - | TestLevelNum | State, County, District, School |  | Short Integer |
| - | TestLevelName | State, County, District, School |  | Text, 50 |
| - | TestOrder | State, County, District, School |  | Short Integer |
| - | Subgroup | State, County, District, School | Number used for faster query results<ul><li>0 = All students</li><li>13 = Limited English Proficient = ELL</li><li>12 = Students with Disabilities = SPED</li><li>10 = Free &amp; Reduced Lunch = FRL</li><li>15 _=_ Income Eligibility 1 = Free Lunch</li><li>16 = Income Eligibility 2 = Reduced Lunch</li><li>11 = Migrant</li><li>14 = Homeless</li></ul> | Short Integer |
| Subgroup | SubgroupDef | State, County, District, School | Drill down of subgroups of students, based on data from SAIS. Groups reported are:<ul><li>All students = Includes all students with no subgroup breakdown</li><li>Limited English Proficient = ELL =Students identified as English language learners</li><li>Students with Disabilities = SPED = Students with a disability</li><li>Free &amp; Reduced Lunch = FRL = Students qualified for free or reduced lunch</li><li>Income Eligibility 1 = Free Lunch = Economically disadvantaged students qualified for free lunch</li><li>Income Eligibility 2 = Reduced Lunch = Economically disadvantaged students qualified for reduced lunch</li><li>Migrant = Students identified as having a Migrant Student need</li><li>Homeless = Students identified as having a homeless student need</li></ul> | Text, 25 |
| - | Cohort | State, County, District, School |  | Short Integer |
| Number Tested | Num_Tested | State, County, District, School |  | Double |
| Percent Passing | PCT_Passing | State, County, District, School | The percentage of students passing AzMERIT and NCSC. Computed as the percentage of students with valid scores who earned a “Level 3” or “Level 4” | Double |
| - | PCT_Redacted | State, County, District, School |  | Double |
| Percent Proficiency Level 1 | PCT_PL1 | State, County, District, School | The percentage of students who earned an AzMERIT score in the "Minimally Proficient" performance or a NCSC performance “Level 1” | Double |
| Percent Proficiency Level 2 | PCT_PL2 | State, County, District, School | The percentage of students who earned an AzMERIT score in the "Partially Proficient" performance or a NCSC performance “Level 2” | Double |
| Percent Proficiency Level 3 | PCT_PL3 | State, County, District, School | The percentage of students who earned an AzMERIT score in the "Proficient" performance or a NCSC performance “Level 3”. This is the level determined by the State Board as "Passing" | Double |
| Percent Proficiency Level 4 | PCT_PL4 | State, County, District, School | The percentage of students who earned an AzMERIT score in the "Highly Proficient" performance or a NCSC performance “Level 4” | Double |