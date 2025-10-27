<div class="row">
  <div class="column">
    <img src="./images/MAG-logo1.png" width="200">
    <img src="./images/arizona-edu-logo_200px.png" width="200">
  </div>
</div>

## Enrollment by Grade

### Tags
`enrollment, counts, grade level, education level, education, K-12, students, state, county, district, LEA, school, Arizona Department of Education, ADE, Arizona`

### Summary
Shows school enrollment counts of students by grade level (PK-12), by state, county, district, and school in each Arizona public schools.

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
2024 | 2023-2024 | ADE | |
2025 | 2024-2025 | ADE | |



### Enrollment by Grade
**ADE Column Name** | **MAG Column Name** | **Geography** | **Definition &amp; Values** | **Data Type**
:---: | :---: | --- | --- | :---:
Fiscal Year | FiscalYear | State, County, LEA, School | Fiscal year of student count – i.e. 2019 | Short Integer
| | SchoolYear | State, County, LEA, School | School year of student count – i.e. 2018-2019 | Text, 9
| | EntityID | State, County, LEA, School | The registered School, LEA or Charter Holder Entity ID number This number should be unique and not duplicated in this column.<ul><li>EntityID = CountyEntityID when LEAEntityID is null and SchoolEntityID is null</li><li>EntityID = LEAEntityID when SchoolEntityID is null</li><li>EntityID = SchoolEntityID when SchoolEntityID is not null</li></ul>  | Double
LEA Name | LEAName | State, County, LEA, School | Name of LEA or charter holder | Text, 100
LEA Entity ID | LEAEntityID | State, County, LEA, School | The registered lea or charter holder Entity ID number | Double
School Name | SchoolName | State, County, LEA, School | Name of school | Text, 100
School Entity ID | SchoolEntityID | State, County, LEA, School | The registered school Entity ID number – This number should be unique and not duplicated in this column | Double
| | LEACTDS | State, County, LEA, School | Nine (9) digit number that the Arizona Department of Education uses to identify Arizona public LEA's and charter holders | Text, 9
| | SchoolCTDS | State, County, LEA, School | Nine (9) digit number that the Arizona Department of Education uses to identify Arizona public and charter schools | Text, 9
| | CountyEntityID | State, County, LEA, School |<ul><li>Statewide = -1</li><li>Apache County = 338</li><li>Cochise County = 339</li><li>Coconino County = 340</li><li>Gila County = 341</li><li>Graham County = 342</li><li>Greenlee County = 343</li><li>La Paz County = 352</li><li>Maricopa County = 344</li><li>Mohave County = 345</li><li>Navajo County = 346</li><li>Pima County = 347</li><li>Pinal County = 348</li><li>Santa Cruz County = 349</li><li>Yavapai County = 350</li><li>Yuma County = 351</li></ul>  [County EntityID](County-EntityID-Data-Dictionary)| Double
| County | CountyName | State, County | Name of County | Text, 25
| | EntityClass | State, County, LEA, School | Classification of Entity<ul><li>All</li><li>Public</li><li>Charter</li><li>Alternative</li><li>Private</li><li>BIA</li><li>Unknown</li></ul>  [Entity Class](Entity-Class)| Text, 25
| | EntityType | State, County, LEA, School | Entity Types<ul><li>State</li><li>County</li><li>LEA</li><li>School</li></ul>  [Entity Type](Entity-Type) | Text, 10
| | LEAType | LEA, School | LEA Types<ul><li>All</li><li>Elementary</li><li>Secondary</li><li>Unified</li><li>Charter</li><li>Accommodation</li><li>Residential</li><li>Vocational/Technical</li></ul>  [District Type](District-Type)| Text, 25
| | SchoolType | LEA, School | School Types<ul><li>All Grades</li><li>Elementary</li><li>Middle</li><li>High School</li><li>Accommodation</li><li>Residential</li><li>Distance Learning</li></ul>  [School Type](School-Type)| Text, 25
PS | PS | State, County, LEA, School | Count of registered preschoolers | Double
KG | KG | State, County, LEA, School | Count of registered kindergarteners | Double
1 | G1 | State, County, LEA, School | Count of registered 1st graders | Double
2 | G2 | State, County, LEA, School | Count of registered 2nd graders | Double
3 | G3 | State, County, LEA, School | Count of registered 3rd graders | Double
4 | G4 | State, County, LEA, School | Count of registered 4th graders | Double
5 | G5 | State, County, LEA, School | Count of registered 5th graders | Double
6 | G6 | State, County, LEA, School | Count of registered 6th graders | Double
7 | G7 | State, County, LEA, School | Count of registered 7th graders | Double
8 | G8 | State, County, LEA, School | Count of registered 8th graders | Double
UE | UE | State, County, LEA, School | Count of ungraded elementary (valid only for KG age students receiving group B SPED services) | Double
9 | G9 | State, County, LEA, School | Count of registered 9th graders | Double
10 | G10 | State, County, LEA, School | Count of registered 10th graders | Double
11 | G11 | State, County, LEA, School | Count of registered 11th graders | Double
12 | G12 | State, County, LEA, School | Count of registered 12th graders | Double
Total | Total | State, County, LEA, School | Total count of registered students.  Total may be different from aggregated total due to student redactions. | Double


