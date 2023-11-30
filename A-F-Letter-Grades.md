## ADE A-F Letter Grades Data Schema

### Tags
`letter grades, achievement profile, A-F, proficiency, academic growth, indicators, school, K-12, education, students, state, county, district, LEA, school, ADE, statewide, Arizona`

### Summary
A Schools accountability letter grade showing the school's annual achievement measure. A-F letter grades are given by the Arizona Department of Education (ADE) for every school in the state based on an A through F scale that measures year to year student academic growth and other indicators on school success.  The data are created to serve as base information for use in GIS systems for a variety of planning and analysis purposes. These data do not represent a legal record.

### Description
The A-F Accountability System is designed to empower schools to achieve and increase student success in Arizona. It provides schools with feedback on what areas they are excelling and in what areas they may need to focus on. It is a tool to help schools improve, parents to better understand what school is  best for their child with empowering quantitative information when making school choices, and to help the state, policy makers and community leaders identify which schools are in need of support and how to better prioritize resources.

The A-F Letter Grade System was created to provide clear, easy-to-understand information to parents so that they can base their educational decisions on the best information available about the overall academic performance of schools and districts/charter holders.

### Data Suppression
None

### Credits
* Arizona Department of Education (ADE)
* Maricopa Association of Governments (MAG) and the MAG member agencies 

### Use Limitations
Data may be used only by the licensee and only for the non-commercial purposes stated in such licensee's request. Data is provided on an "as is" basis, with no warranties, express or implied, including, but not limited to, any warranties of accuracy, merchantability or fitness for a particular purpose. The licensee shall be solely responsible, and MAG shall have no liability, for the accuracy, selection, installation, use, efficiency and suitability of any data or documentation provided to licensee by MAG. In no event shall MAG be liable to the licensee for any damages arising from or related to any use or loss of the data. The licensee is advised to use the data with caution and to independently verify accuracy. For information regarding commercial use

### Letter Grades Data Sets
**Fiscal Year** | **School Year** | **File Info** | **Data Source**
--- | --- | --- | ---
2011 | 2010-2011 | I:\Data\Schools\Schools\_K12\LetterGrades\Original\_Data | ADE - Online |
2012 | 2011-2012 | I:\Data\Schools\Schools\_K12\LetterGrades\Original\_Data | ADE - Online |
2013 | 2012-2013 | I:\Data\Schools\Schools\_K12\LetterGrades\Original\_Data | ADE - Online |
2014 | 2013-2014 | Not Available | N/A |
2015 | 2014-2015 | Not Available | N/A |
2016 | 2015-2016 | Not Available | N/A |
2017 | 2016-2017 | I:\Data\Schools\Schools\_K12\LetterGrades\Original\_Data | ADE - Online |
2018 | 2017-2018 | I:\Data\Schools\Schools\_K12\LetterGrades\Original\_Data | ADE - Online |
2019 | 2018-2019 | I:\Data\Schools\Schools\_K12\LetterGrades\Original\_Data | ADE - Online |
2020 | 2019-2020 | I:\Data\Schools\Schools\_K12\LetterGrades\Original| ADE - Online | Same as FY2019 Grades
2021 | 2020-2021 | No Data available | Not Issues this year | Paused because of COVID
2022 | 2021-2022 | I:\Data\Schools\Schools\_K12\LetterGrades\Original | ADE - Online |
2023 | 2022-2023 | I:\Data\Schools\Schools\_K12\LetterGrades\Original | ADE - Online |

### School Letter Grades Data Table
**ADE Column Name** | **MAG Column Name** | **Geography** | **Definition &amp; Values** | **Data Type**
--- | --- | --- | --- | ---
Fiscal Year | FY | School, District | Fiscal year of student count | Short Integer
LEA Entity ID | DistrictEntityID | School, District | The registered district or charter holder Entity ID number | Double
LEA Name | DistrictName | School, District | Name of District or charter holder | Text, 100
School Entity ID | SchoolEntityID | School | The registered school Entity ID number | Double
School Name | SchoolName | School | Name of school | Text, 100
County | CountyName | School | Name of County | Text, 25
Charter | Charter | School | Is the school a charter:<ul><li>Y</li><li>N</li></ul>| Text, 1
Model | Model | School | What type of school model:<ul><li>K-8</li><li>9-12</li><li>Hybrid</li><li>Alternative</li></ul>| Text, 15
Total Percentage Earned| PCT_Earned | School | | Double
Letter Grade | LetterGrade | School | Letter Grades:<ul><li>A = Excellent</li><li>B = Highly Performing</li><li>C = Performing</li><li>D = Minimally Performing</li><li>F = Failing</li><li>UR = Under Review</li><li>NR = Not Rated</li></ul>| Text, 2

### Letter Grades Performance Descriptors
| Letter Grade | Level of Performance | Descriptor |
| :---------: | :-------------: | ------- |
| A | Excellent | “A” schools may not meet each of these descriptors <ul><li>Distinguished performance on the statewide assessment.</li><li>Significant student growth.</li><li>High 4 year graduation rates.</li><li>Students are on track to proficiency.</li><li>Overall performance is significantly higher than state average.</li></ul>
| B | Highly Performing | <ul><li>High performance on statewide assessment; and/or</li><li>Significant student growth; and/or</li><li>Higher 4 year graduation rates; and/or</li><li>Moving students to proficiency at a higher rate than state average.</li></ul>
| C | Performing | <ul><li>Adequate performance but needs improvement on some indicators including proficiency, growth or graduation rate.</li></ul>
| D | Minimally Performing | <ul><li>Inadequate performance in proficiency, growth and/or 4 year graduation rate relative to the state average</li></ul>
| F | Failing | <ul><li>Systematic failures in proficiency, growth and graduation rates (below 67%).</li><li>Performance is in bottom 5% of the state</li></ul>
| UR | Under Review | <ul><li>A school's letter grade is not published during an appeal</li></ul>
| NR | Not Rated | <ul><li>School is not rated due to insufficient data, primarily because the school did not have a sufficient number of students</li></ul>