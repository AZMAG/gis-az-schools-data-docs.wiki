# Arizona Schools Data Table
<div class="row">
  <div class="column">
    <img src="./images/MAG-logo1.png" width="200">
   <img src="./images/arizona-edu-logo_200px.png" width="200">
  </div>
</div>

## Tags
points, locations, schools, learning sites, public schools, charter schools, middle school, elementary school, grade school, high school, school districts, Arizona Department of Education, ADE, education, statewide, AZ, Arizona

## Summary
The data are created to serve as base information for use in GIS systems for a variety of planning and analysis purposes. These data do not represent a legal record.

## Description
This data set is a general reference for schools or "learning sites" in Arizona. It represents schools from the AZ Department of Education, both public schools and charter schools.

* [NCES](https://nces.ed.gov/ccd/schoolsearch/)
* [ADE School Finance](http://www.ade.az.gov/schoolfinance/forms/LEAQuery/InformationRequest.aspx)

## Credits
Arizona Department of Education (ADE), Arizona Department of Environmental Quality (ADEQ), and Maricopa Association of Governments (MAG)

## Use Limitations
Data may be used only by the licensee and only for the non-commercial purposes stated in such licensee's request. Data is provided on an "as is" basis, with no warranties, express or implied, including, but not limited to, any warranties of accuracy, merchantability or fitness for a particular purpose. The licensee shall be solely responsible, and MAG shall have no liability, for the accuracy, selection, installation, use, efficiency and suitability of any data or documentation provided to licensee by MAG. In no event shall MAG be liable to the licensee for any damages arising from or related to any use or loss of the data. The licensee is advised to use the data with caution and to independently verify accuracy. For information regarding commercial use of the data, see Arizona Revised Statutes section 39-121.03.

## Data Schema

| MAG Column Name  | Geography | Definition & Values | Data Type |
| :--------------: | :-------: | ------------------- | :-------: |
|     EntityID     |           | The registered School, District or Charter Holder Entity ID number. This number should be unique and not duplicated in this column.<ul><li>EntityID = CountyEntityID when DistrictEntityID is null and SchoolEntityID is null</li><li>EntityID = DistrictEntityID when SchoolEntityID is null</li><li>EntityID = SchoolEntityID when SchoolEntityID is not null</li></ul> | Double |
|  CountyEntityID  |           |                     |           |
| DistrictEntityID |           |                     |           |
|  SchoolEntityID  |           |                     |           |
|   DistrictCTDS   |           |                     |           |
|    SchoolCTDS    |           |                     |           |
|     NCES_DID     |           |                     |           |
|     NCES_SID     |           |                     |           |
|     ADEQ_ID      |           |                     |           |
|      PreID       |           |                     |           |
|     MAGSCHID     |           |                     |           |
|      MAG_ID      |           |                     |           |
|    CountyName    |           |                     |           |
|   DistrictName   |           |                     |           |
|    SchoolName    |           |                     |           |
|     ALT_NAME     |           |                     |           |
|   EntityClass    |           |                     |           |
|    EntityType    |           |                     |           |
|   DistrictType   |           |                     |           |
|    SchoolType    |           |                     |           |
|      Model       |           |                     |           |
|     PAddress     |           |                     |           |
|      PCity       |           |                     |           |
|      PState      |           |                     |           |
|       ZIP5       |           |                     |           |
|       ZIP4       |           |                     |           |
|   GradeLevels    |           |                     |           |
|     MinGrade     |           |                     |           |
|     MaxGrade     |           |                     |           |
|   GradesServed   |           |                     |           |
|    KinderType    |           |                     |           |
|       PreK       |           |                     |           |
|       Elem       |           |                     |           |
|       Midd       |           |                     |           |
|       High       |           |                     |           |
|      Phone       |           |                     |           |
|     Website      |           |                     |           |
|    NCES_LCode    |           |                     |           |
|      Locale      |           |                     |           |
|      Status      |           |                     |           |
|     ADD_YEAR     |           |                     |           |
|     DEL_YEAR     |           |                     |           |
|    DEL_REASON    |           |                     |           |
|      SOURCE      |           |                     |           |
|      QA_QC       |           |                     |           |
|       Loc        |           |                     |           |
|       lat        |           |                     |           |
|       lon        |           |                     |           |
|       temp       |           |                     |           |
|      maplit      |           |                     |           |