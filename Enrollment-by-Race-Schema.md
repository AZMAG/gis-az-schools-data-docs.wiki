<div class="row">
  <div class="column">
    <img src="./images/MAG-logo1.png" width="200">
    <img src="./images/arizona-edu-logo_200px.png" width="200">
  </div>
</div>

## Enrollment by Race

### Tags
`enrollment, counts, demographics, subgroups, gender, ethnicity, ELL, SPED, FRL, education, K-12, students, state, county, district, LEA, school, Arizona Department of Education, ADE, Arizona`

### Summary
Shows school enrollment counts of students by demographics, by state, county, district, and school in each Arizona public schools.

The data are created to serve as base information for use in GIS systems for a variety of planning and analysis purposes. These data do not represent a legal record.

### Description
Enrollment data are of public school enrollment from preschool through grade 12 grade. Enrollment counts are of students enrolled on October 1st of each school year. The enrollment counts are available at the Statewide, County, District or LEA, and School levels. The enrollment counts are further broken down into the following demographics: Gender, Ethnicity, English Language Learner (ELL), Free/Reduced Lunch (FRL), Student with a disability (SPED).

`*` - Asterisks in the original documents below represent numbers under ten not publicly reported per the Family Educational Rights and Privacy Act of 1974 (FERPA).

`null` - in the final documents represent numbers under ten not publicly reported - Redacted Information

_Important Note: In order to comply with federal requirements, starting with the 2010-2011 school year the following changes have been made in how students’ race and ethnicity are reported. Please see the Federal Race/Ethnicity Data Guidance for further details._

_The ethnic identification of Hispanic is separated from racial identification, so a student now may be reported as Hispanic and White, or Hispanic and Native American, etc._
_Students reported as Hispanic are counted as Hispanic regardless of their racial identification._

_An additional racial category “Native Hawaiian or Other Pacific Islander” has been added._
_Students now may be reported in more than one racial category. Multi-racial students who are not Hispanic are now counted in a separate multi-racial group._

This data is what is available from ADE’s website for public download.  This is the data currently being utilized.

[Enrollment Data Download Location](https://www.azed.gov/accountability-research/data/) - ADE Accountability & Research

This data set features historical data from the 2010-2011 school year to the present. 

### Credits
Arizona Department of Education (ADE) and Maricopa Association of Governments (MAG)

### Use Limitations
Data may be used only by the licensee and only for the non-commercial purposes stated in such licensee's request. Data is provided on an "as is" basis, with no warranties, express or implied, including, but not limited to, any warranties of accuracy, merchantability or fitness for a particular purpose. The licensee shall be solely responsible, and MAG shall have no liability, for the accuracy, selection, installation, use, efficiency and suitability of any data or documentation provided to licensee by MAG. In no event shall MAG be liable to the licensee for any damages arising from or related to any use or loss of the data. The licensee is advised to use the data with caution and to independently verify accuracy. For information regarding commercial use of the data, see Arizona Revised Statutes section 39-121.03.

### Enrollment Data Sets
**FiscalYear** | **School Year** | **Source** | **Info** |
:---: | :---: | :---: | --- |
2011 | 2010-2011 | ADE | |
2012 | 2011-2012 | ADE | |
2013 | 2012-2013 | ADE | |
2014 | 2013-2014 | ADE | |
2015 | 2014-2015 | ADE | |
2016 | 2015-2016 | ADE | |
2017 | 2016-2017 | ADE | |
2018 | 2017-2018 | ADE | |
2019 | 2018-2019 | ADE | |
2020 | 2019-2020 | ADE | |
2021 | 2020-2021 | ADE | |
2022 | 2021-2022 | ADE | |
2023 | 2022-2023 | ADE | |

### Enrollment by Race
| **ADE Column Name** | **MAG Column Name** | **Geography** | **Definition &amp; Values** | **Data Type**
:---: | :---: | --- | --- | :---:
Fiscal Year | FY | State, County, District, School | Fiscal year of student count – i.e. 2019 | Short Integer
| | SchoolYear | State, County, District, School | School year of student count – i.e. 2018-2019 | Text, 9
| | EntityID | State, County, District, School | The registered School, District or Charter Holder Entity ID numberThis number should be unique and not duplicated in this column.<ul><li>EntityID = CountyEntityID when DistrictEntityID is null and SchoolEntityID is null</li><li>EntityID = DistrictEntityID when SchoolEntityID is null</li><li>EntityID = SchoolEntityID when SchoolEntityID is not null</li></ul>| Double
LEA Name | DistrictName | State, County, District, School | Name of District or charter holder | Text, 100
LEA Entity ID | DistrictEntityID | State, County, District, School | The registered district or charter holder Entity ID number | Double
School Name | SchoolName | State, County, District, School | Name of school | Text, 100
School Entity ID | SchoolEntityID | State, County, District, School | The registered school Entity ID number – This number should be unique and not duplicated in this column | Double
| | DistrictCTDS | State, County, District, School | Nine (9) digit number that the Arizona Department of Education uses to identify Arizona public districts and charter holder districts | Text, 9
| | SchoolCTDS | State, County, District, School | Nine (9) digit number that the Arizona Department of Education uses to identify Arizona public and charter schools | Text, 9
| | CountyEntityID | State, County, District, School |<ul><li>Statewide = -1</li><li>Apache County = 338</li><li>Cochise County = 339</li><li>Coconino County = 340</li><li>Gila County = 341</li><li>Graham County = 342</li><li>Greenlee County = 343</li><li>La Paz County = 352</li><li>Maricopa County = 344</li><li>Mohave County = 345</li><li>Navajo County = 346</li><li>Pima County = 347</li><li>Pinal County = 348</li><li>Santa Cruz County = 349</li><li>Yavapai County = 350</li><li>Yuma County = 351</li></ul>  [County Entity ID](County-EntityID-Data-Dictionary)| Double
| County | CountyName | State, County | Name of County | Text, 25
| | EntityClass | State, County, District, School | Classification of Entity<ul><li>All</li><li>Public</li><li>Charter</li><li>Alternative</li><li>Private</li><li>BIA</li></ul> [Entity Class](Entity-Class) | Text, 25
| | EntityType | State, County, District, School | Entity Types<ul><li>State</li><li>County</li><li>District</li><li>School</li></ul> [Entity Type](Entity-Type) | Text, 10
| | DistrictType | District, School | District Types<ul><li>Elementary</li><li>Secondary</li><li>Unified</li><li>Charter</li><li>Accommodation</li><li>Residential</li><li>Vocational/Technical</li></ul>  [District Type](District-Type) | Text, 25
| | SchoolType | District, School | School Types<ul><li>Elementary</li><li>Middle</li><li>High School</li><li>Accommodation</li><li>Residential</li><li>Distance Learning</li></ul>  [School Type](School-Type)| Text, 25
| | Subgroup | School | Number used for faster query results<ul><li>0 = All students</li><li>13 = Limited English Proficient = ELL</li><li>12 = Students with Disabilities = SPED</li><li>10 = Free &amp; Reduced Lunch = FRL</li><li>15 _=_ Income Eligibility 1 = Free Lunch</li><li>16 = Income Eligibility 2 = Reduced Lunch</li><li>11 = Migrant</li><li>14 = Homeless</li></ul>  [Subgroup](Subgroup)| Short Integer
Subgroup | SubgroupDef | School | Drilldown of subgroups of students, based on data from SAIS. Groups reported are:<ul><li>All students = Includes all students with no subgroup breakdown</li><li>Limited English Proficient = ELL =Students identified as English language learners</li><li>Students with Disabilities = SPED = Students with a disability</li><li>Free &amp; Reduced Lunch = FRL = Students qualified for free or reduced lunch</li><li>Income Eligibility 1 = Free Lunch = Economically disadvantaged students qualified for free lunch</li><li>Income Eligibility 2 = Reduced Lunch = Economically disadvantaged students qualified for reduced lunch</li><li>Migrant = Students identified as having a Migrant Student need</li><li>Homeless = Students identified as having a homeless student need</li></ul>  [Subgroup](Subgroup)| Text, 25
Female | Female | State, County, District, School | Count of students who reported Female as their gender | Double
Male | Male | State, County, District, School | Count of students who reported Male as their gender | Double
Total | GenderTotal | State, County, District, School | Total count of registered students.  Total may be different from aggregated total due to student redactions.   | Double
Asian | Asian | State, County, District, School | Count includes only students who reported Asian as their sole race and did not report Hispanic/Latino ethnicity | Double
American Indian/Alaskan Native | NativeAmerican | State, County, District, School | Count includes only students who reported American Indian or Alaska Native as their sole race and did not report Hispanic/Latino ethnicity | Double
Black/African American | Black | State, County, District, School | Count includes only students who reported African American as their sole race and did not report Hispanic/Latino ethnicity | Double
Hispanic/Latino | Hispanic | State, County, District, School | Count includes students of any race who identify as Hispanic or Latino | Double
White | White | State, County, District, School | Count includes only students who reported White as their sole race and did not report Hispanic/Latino ethnicity | Double
Native Hawaiian/Pacific Islander | PacificIslander | State, County, District, School | Count includes only students who reported Native Hawaiian or Other Pacific Islander as their sole race and did not report Hispanic/Latino ethnicity | Double
Multiple Races | Multiracial | State, County, District, School | Count includes any combination of two or more races and not Hispanic/Latino ethnicity | Double
Missing Ethnicity | MissingEthnicity | State, County, District, School | Count includes only students who do not report any ethnicty. | Double
Total | Total | State, County, District, School | Total count of registered students.  Total may be different from aggregated total due to student redactions. | Double