## Least Restrictive Environment (LRE) Data Schema

### Tags
`school, education, SPED, special needs education, LRE, Arizona`

### Summary
Least Restrictive Environment (LRE) reporting for students with disabilities in grades K-12 and preschool.  What percentage of time is the student in the regular classroom? The data are created to serve as base information for use in GIS systems for a variety of planning and analysis purposes.

### Description
Least Restrictive Environment (LRE) is the requirement in federal law that students with disabilities receive their education, to the maximum extent appropriate, with nondisabled peers and that special education students are not removed from regular classes unless, even with supplemental aids and services, education in regular classes cannot be achieved satisfactorily.   Least restrictive environment (LRE) means kids who get special education should be in the same classrooms as other kids as much as possible.

This data shows Arizona school districts, their count of Preschool SPED and their LRE code, count , and percentage.

For Fiscal Years 2018 - 2021

### Credits
* Arizona Department of Education - Health and Nutrition Services
* Maricopa Association of Governments (MAG) and the MAG member agencies

### Use Limitations
Data may be used only by the licensee and only for the non-commercial purposes stated in such licensee's request. Data is provided on an "as is" basis, with no warranties, express or implied, including, but not limited to, any warranties of accuracy, merchantability or fitness for a particular purpose. The licensee shall be solely responsible, and MAG shall have no liability, for the accuracy, selection, installation, use, efficiency and suitability of any data or documentation provided to licensee by MAG. In no event shall MAG be liable to the licensee for any damages arising from or related to any use or loss of the data. The licensee is advised to use the data with caution and to independently verify accuracy. For information regarding commercial use of the data, see Arizona Revised Statutes section 39-121.03.

### Data Schema
**ADE Column Name** | **MAG Column Name** | **Geography** | **Definition &amp; Values** | **Data Type**
:---: | --- | :---: | --- | :---:
Year | FY | - | Fiscal year of student count – i.e. 2019 | Short Integer
School Year | SchoolYear |  - | School year of student count – i.e. 2018-2019 | Text, 9
|- | CountyEntityID | County | The registered county Entity ID number  <div>[County EntityID](County-EntityID-Data-Dictionary)</div> | Double
LEA Entity ID | DistrictEntityID | District | The registered district or charter holder Entity ID number | Double
LEA Name | DistrictName | District | Name of District or charter holder | Text, 100
LRE Code | LRECode | District | Least restrictive environment (LRE) school code | Text, 5
LRE Count | LRECount | District | Count of students who qualify for LRE | Double
PS SPED Count | PS_SPED_Count | District | SPED Preschools student count | Double
Percentage | PCT_LRE | District | Percentage of students qualifying for LRE | Double

LRE Legend can be found here: [LRE Legend PDF](https://www.azed.gov/sites/default/files/2017/04/AzEDS%20SPED%20Codes.pdf)
