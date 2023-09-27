# Teaching Strategies GOLD (TSG) Data Schema

### Tags
`preschool, early learning, early childhood, TSG, assessment, literacy, language, schools, education, students, ADE, Arizona`

### Summary
Arizona's state-approved ongoing progress monitoring tool for preschool is Teaching Strategies GOLD (TSG). Data collected through the use of this valid and reliable assessment tool helps to inform instruction and lesson planning as well as provides information routinely to address individual needs of children. This information assists educators in identifying where a child is at in relation to their optimal development. Arizona assesses its progress towards identifying the school readiness of children through the use of TSG.  The data are created to serve as base information for use in GIS systems for a variety of planning and analysis purposes. These data do not represent a legal record.

### Description
Teaching Strategies GOLD is a ongoing observational system for assessing children from birth through kindergarten. It helps teachers to observe children in the context of every day experiences, which is an effective way to learn what they know and can do. TSG is based on 38 objectives for development and learning that include predictors of school success and are based on school readiness standards. The objectives are aligned with the Common Core State Standards, state early learning guidelines, and the Head Start Child Development and Early Learning Framework. Teachers use these objectives to focus their observations as they gather information to make informed classroom decisions.

The Arizona Department of Education (ADE), Early Childhood Education (ECE) Unit uses child outcome data in TSG to submit its Annual Performance Report (APR) to the Office of Special Education Programs (OSEP). By reviewing trend level data, ADE ECE makes statewide decisions on professional development and identifies supports needed throughout Arizona.

[ADE-ECE: Teaching Strategies Gold](https://www.azed.gov/ece/teaching-strategies-gold)

There are 38 objectives in the TSG assessment that cover 10 areas of development and learning. They include broad developmental areas content areas, and English language acquisition. 

The MapLIT application is only focused on some of these objectives.

Data comes from Teaching Strategies GOLD Snapshot Reports
 
### Data Suppression


### Credits
* Arizona Department of Education
* Maricopa Association of Governments (MAG) and the MAG member agencies 

### Use Limitations
Data may be used only by the licensee and only for the non-commercial purposes stated in such licensee's request. Data is provided on an "as is" basis, with no warranties, express or implied, including, but not limited to, any warranties of accuracy, merchantability or fitness for a particular purpose. The licensee shall be solely responsible, and MAG shall have no liability, for the accuracy, selection, installation, use, efficiency and suitability of any data or documentation provided to licensee by MAG. In no event shall MAG be liable to the licensee for any damages arising from or related to any use or loss of the data. The licensee is advised to use the data with caution and to independently verify accuracy. For information regarding commercial use of the data, see Arizona Revised Statutes section 39-121.03.

### Current Data Available
| **Year** | **Quarter** | **Avalible** |
|----------|-------------|--------------|
|   2022   | Fall        |      [x]     |
|   2022   | Winter      |              |
|   2022   | Spring      |      [x]     |
|   2023   | Fall        |      [x]     |
|   2023   | Winter      |      [x]     |
|   2023   | Spring      |              |

### Data Schema
| **ADE Column Name**  | **MAG Column Name** | **Definition &amp; Values** | **Data Type** |
|----------------|---------------|---------------------|:---------:|
| Excel Row Number | OrigOBJID       | The original Excel row number used for reference                    | Double    |
| -                | FiscalYear      | Fiscal year of student count – i.e. 2019 | Short |
| -                | SchoolYear      | School year of student count – i.e. 2018-2019 | Text, 9 |
| -                | ProgramLevel      | Program level of students tested <ul><li>3yo</li><li>4yo</li><li>All</li></ul> | Text, 3 |
| -                | Quarter         | The quarter where the testing was conducted.  <ul><li>Fall</li><li>Winter</li><li>Spring</li></ul>                    | Text, 6   |
| -                | Area            | The area of assessment. <ul><li>Language</li><li>Literacy</li><li>Social-Emotional</li></ul>                    | Text, 20  |
| -                | Objective       | The learning objective for area of assessment. - i.e. [8a, 10b, Language ]<br /> see reference document for key - [TSG Data Info](TSG-Data-Info)                  | Text, 10   |
| -                | EntityID        | The unique identifying number given to the registered LEA, District, Charter Holder, or School. <ul><li>EntityID = DistrictEntityID when SchoolEntityID is null</li><li>EntityID = SchoolEntityID when SchoolEntityID is not null</li></ul> | Double    |
| Entity ID        | OrigEntityID    | The original Entity ID provided by ADE, may not be provided.                    | Double    |
| -                | EntityType      | Site Entity Type <br /> see reference document for key - [Entity Type](Entity-Type)| Text, 25  |
| Site Name        | SiteName        | Name of Pre K site  | Text, 100 |
| Below Count      | Below_CNT       | Count of students below program expectations.                    | Double    |
| Below %          | Below_PCT       | Percent of students below program expectations.                    | Double    |
| Below Mean       | Below_Mean      | Mean of students below program expectations.                    | Double    |
| Meeting Count    | Meeting_CNT     | Count of students meeting program expectations.                    | Double    |
| Meeting %        | Meeting_PCT     | Percent of students meeting program expectations.                    | Double    |
| Meeting Mean     | Meeting_Mean    | Mean of students meeting program expectations.                    | Double    |
| Exceeding Count  | Exceeding_CNT   | Count of students exceeding program expectations.                     | Double    |
| Exceeding %      | Exceeding_PCT   | Percent of students exceeding program expectations.                     | Double    |
| Exceeding Mean   | Exceeding_Mean  | Mean of students exceeding program expectations.                    | Double    |

[Back to Top](#tags)