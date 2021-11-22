# TSG Data Schema

| ADE Column Name  | MAG Column Name | Definition & Values | Data Type |
|------------------|-----------------|---------------------|-----------|
| Excel Row Number | OrigOBJID       | The original Excel row number used for reference                    | Double    |
| -                | FiscalYear      | Fiscal year of student count – i.e. 2019 | Short |
| -                | SchoolYear      | School year of student count – i.e. 2018-2019 | Text, 9 |
| -                | GradeLevel      | Grade level of students tested <ul><li>3yo</li><li>4yo</li><li>All</li></ul> | Text, 3 |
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