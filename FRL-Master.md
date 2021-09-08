### Free &amp; Reduced Data Schema

**ADE Column Name** | **MAG Column Name** | **Geography** | **Definition &amp; Values** | **Data Type**
:---: | --- | :---: | --- | :---:
Year | FY | School | Fiscal year of student count | Short Integer
LEA Entity ID | DistrictEntityID | School | The registered district or charter holder Entity ID number | Double
District CTDS | DistrictCTDS | School | Nine (9) digit number that the Arizona Department of Education uses to identify Arizona public districts and charter holder districts | Text, 9
LEA Name | DistrictName | School | Name of District or charter holder | Text, 100
School Entity ID | SchoolEntityID | School | The registered school Entity ID number | Double
School CTDS | SchoolCTDS | School | Nine (9) digit number that the Arizona Department of Education uses to identify Arizona public and charter schools | Text, 9
School Name | SchoolName | School | Name of school | Text, 100
County | CountyName | School | Name of County i.e. Maricopa | Text, 25
Program Participation | ProgramPart | School | Regulations for provisions determining eligibility for free and reduced meals in schools | Text, 75
Enrollment | Enrollment | School | School student enrollment | Double
Published FRL Percentage | FRL | School | Percent of free and reduced students identified in the school | Text, 10
-| PCT\_FRL | School | Percent of free and reduced students identified in the school | Double