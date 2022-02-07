## Chronic Absence Data Schema

### Tags
`table, absences, chronic, schools, public school, charter school, elementary schools, school district, education, learning sites, ADE, Arizona Department of Education, statewide, AZ, Arizona`

### Summary
Chronic Absence Rate is a measure of how much school a student misses for any reason. It is a measure of how many students miss more than 10% or more than 18 days, including excused and unexcused absences and suspensions. The data are created to serve as base information for use in GIS systems for a variety of planning and analysis purposes. These data do not represent a legal record.

### Description
These data contain the chronic absence rate for the state, district, and school levels. Chronic absence is a measure of how much school a student misses for any reason. The Chronic Absence Rate is defined as the percentage of students absent from school more than 18 days or 10% of the school year, including excused and unexcused absences and suspensions. 
 
### Credits
* Maricopa Association of Governments (MAG) and the MAG member agencies
* Read On Arizona
* Arizona Department of Education (ADE)

### Use Limitations
Data may be used only by the licensee and only for the non-commercial purposes stated in such licensee's request. Data is provided on an "as is" basis, with no warranties, express or implied, including, but not limited to, any warranties of accuracy, merchantability or fitness for a particular purpose. The licensee shall be solely responsible, and MAG shall have no liability, for the accuracy, selection, installation, use, efficiency and suitability of any data or documentation provided to licensee by MAG. In no event shall MAG be liable to the licensee for any damages arising from or related to any use or loss of the data. The licensee is advised to use the data with caution and to independently verify accuracy. For information regarding commercial use of the data, see Arizona Revised Statutes section 39-121.03.

### Data Schema
|       Field Name       | Definition & Values                                                                                       | Data Type |
|:----------------------:|-----------------------------------------------------------------------------------------------------------|-----------|
| FiscalYear             | Fiscal year of student information                                                                        | Short     |
| SchoolYear             | School year of student information -i.e. 2018-2019                                                        | Double    |
| EntityID               | The unique identifying number given to the registered LEA, District, Charter Holder, or School. <ul><li>EntityID = DistrictEntityID when SchoolEntityID is null</li><li>EntityID = SchoolEntityID when SchoolEntityID is not null</li></ul>             | Double    |
| CountyEntityID         | <p>The unique identifying number given to the County</p>  [County EntityID](County-EntityID-Data-Dictionary) | Double    |
| DistrictEntityID       | The unique identifying number given to the registered LEA, District or Charter Holder                     | Double    |
| SchoolEntityID         | The unique identifying number given to the registered School or Charter School                            | Double    |
| CountyName             | The name of county in which a LEA, district or school is located. - i.e. Maricopa                         | Text, 25  |
| DistrictName           | Name of LEA, District or charter holder                                                                   | Text, 100 |
| SchoolName             | Name of school                                                                                            | Text, 100 |
| EntityType             | Defines the entity type of the overall record.<ul><li>Unknown</li><li>State</li><li>County</li><li>District</li><li>School</li></ul>  [Entity Type](Entity-Type) | Text, 25 |
| Subgroup               | <span>Subgroup as number used for faster query results</span>  [Subgroup](Subgroup)| Short |
| SubgroupDef             | <span>Drilldown of subgroups of students, based on data from SAIS.</span>  [Subgroup](Subgroup) | Text, 25 |
| GradeLevel             | The grade level of the students, numeric value | Double |
| GradeLevelDef             | The grade level of the students | Text, 5 |
| Chronic             | Number of students who are chronically absent | Double |
| NonChronic             | Number of students who are not chronically absent | Double |
| Total             | Total students counted | Double |
| PCTChronic             | Percent of students who are chronically absent | Double |
| PCTNonChronic             | Percent of students who are not chronically absent | Double |


