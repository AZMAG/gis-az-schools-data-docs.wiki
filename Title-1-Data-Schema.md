## Title I Data Schema

### Tags
`school, education, students, title I, ADE, statewide, Arizona`

### Summary
The Title I program provides financial assistance through state educational agencies to local educational agencies and public schools with high numbers or percentages of poor children to help ensure that all children meet challenging state academic content and student academic achievement standards.  If a school receives Title I funds it becomes a Title I school.  The data are created to serve as base information for use in GIS systems for a variety of planning and analysis purposes. These data do not represent a legal record.

### Description
This school receives Title I funding from the Federal Government which is designated to assist this school with providing all children a significant opportunity to receive a fair, equitable, and high-quality education, and to close achievement gaps.  Title I, under the No Child Left Behind Act (NCLB), provides financial assistance to local educational agencies to meet the needs of special educationally disadvantaged children at preschool, elementary, and secondary school levels. The purpose of Title I is to help all children achieve the state’s academic standards. This is accomplished through supplemental programs that consist of instructional services, instructional support services, school wide reform efforts, and increased involvement of parents in their children’s education.

[http://www.azed.gov/title-i/programs/](http://www.azed.gov/title-i/programs/)

### Data Suppression
None

### Credits
* Arizona Department of Education (ADE)
* Maricopa Association of Governments (MAG) and the MAG member agencies 

### Use Limitations
Data may be used only by the licensee and only for the non-commercial purposes stated in such licensee's request. Data is provided on an "as is" basis, with no warranties, express or implied, including, but not limited to, any warranties of accuracy, merchantability or fitness for a particular purpose. The licensee shall be solely responsible, and MAG shall have no liability, for the accuracy, selection, installation, use, efficiency and suitability of any data or documentation provided to licensee by MAG. In no event shall MAG be liable to the licensee for any damages arising from or related to any use or loss of the data. The licensee is advised to use the data with caution and to independently verify accuracy. For information regarding commercial use of the data, see Arizona Revised Statutes section 39-121.03.

### Title I Current Data Sets
| **Fiscal Year** | **School Year** | **File Info** | **Data Source**
| :---: | :---: | --- | :---:
| 2011 | 2010-2011 | No Data | N/A
| 2012 | 2011-2012 | No Data | N/A
| 2013 | 2012-2013 | No Data | N/A
| 2014 | 2013-2014 | I:\Data\Schools\Schools\_K12\Title\_I\Originals | ADE - Online
| 2015 | 2014-2015 | I:\Data\Schools\Schools\_K12\Title\_I\Originals | ADE - Online
| 2016 | 2015-2016 | I:\Data\Schools\Schools\_K12\Title\_I\Originals | ADE - Online
| 2017 | 2016-2017 | I:\Data\Schools\Schools\_K12\Title\_I\Originals | ADE - Online
| 2018 | 2017-2018 | I:\Data\Schools\Schools\_K12\Title\_I\Originals | ADE - Online
| 2019 | 2018-2019 | I:\Data\Schools\Schools\_K12\Title\_I\Originals | ADE - Online
| 2020 | 2019-2020 | I:\Data\Schools\Schools\_K12\Title\_I\Originals | ADE - Online

### Title I Data Schema
| **ADE Column Name** | **MAG Column Name** | **Geography** | **Definition &amp; Values** | **Data Type**
| :---: | :---: | --- | --- | :---:
| Year | FY | School | Fiscal year of student count | Short Integer
| - | SchoolYear | School | School years of student count | Text, 9
| - | EntityID | School | Fiscal year of student count | Double
| - | CountyEntityID | School | Fiscal year of student count | Double
| LEA Entity ID | DistrictEntityID | School | The registered district or charter holder Entity ID number | Double
| School Entity ID | SchoolEntityID | School | The registered school Entity ID number | Double
| District CTDS | DistrictCTDS | School | Nine (9) digit number that the Arizona Department of Education uses to identify Arizona public districts and charter holder districts | Text, 9
| School CTDS | SchoolCTDS | School | Nine (9) digit number that the Arizona Department of Education uses to identify Arizona public and charter schools | Text, 9
| County | CountyName | School | Name of County i.e. Maricopa | Text, 25
| LEA Name | DistrictName | School | Name of District or charter holder | Text, 100
| School Name | SchoolName | School | Name of school | Text, 100
| TitleI | TitleI | School | Indicates whether a school is considered Title I <ul><li>Y</li><li>N</li></ul>| Text, 1
