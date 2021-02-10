### Schools Data Schema
| **Column Name** | **Definition &amp; Values** | **Data Type** |
| --- | --- | :---: |
| FiscalYear | Fiscal year of student count – i.e. 2019 | Short Integer |
| SchoolYear | School year of student count – i.e. 2018-2019 | Text, 9 |
| CountyEntityID | The registered county Entity ID number | Double |
| DistrictEntityID | The registered district or charter holder Entity ID number | Double |
| SchoolEntityID | The registered school Entity ID number | Double |
| EntityType | Entity Types see reference document for key<ul><li>State</li><li>County</li><li>District</li><li>School</li></ul> | Short |
| EntityClass | Classification of Entity see reference document for key<ul><li>All</li><li>Public</li><li>Charter</li><li>Alternative</li><li>Private</li><li>BIA</li></ul> | Short |
| DistrictType | District Types see reference document for key<ul><li>Elementary</li><li>Secondary</li><li>Unified</li><li>Charter</li><li>Accommodation</li><li>Residential</li><li>Vocational/Technical</li></ul> | Short |
| SchoolType | School Types see reference document for key<ul><li>Elementary</li><li>Middle</li><li>High School</li><li>Accommodation</li><li>Residential</li><li>Distance Learning</li></ul> | Short |
| Model | see reference document for key | Short |

| EntityType | Name of School or District | Text, 100 |

PS | PS | State, County, District, School | Count of registered preschoolers | Double
KG | KG | State, County, District, School | Count of registered kindergarteners | Double
1 | G1 | State, County, District, School | Count of registered 1st graders | Double
2 | G2 | State, County, District, School | Count of registered 2nd graders | Double
3 | G3 | State, County, District, School | Count of registered 3rd graders | Double
4 | G4 | State, County, District, School | Count of registered 4th graders | Double
5 | G5 | State, County, District, School | Count of registered 5th graders | Double
6 | G6 | State, County, District, School | Count of registered 6th graders | Double
7 | G7 | State, County, District, School | Count of registered 7th graders | Double
8 | G8 | State, County, District, School | Count of registered 8th graders | Double
UE | UE | State, County, District, School | Count of ungraded elementary (valid only for KG age students receiving group B SPED services) | Double
9 | G9 | State, County, District, School | Count of registered 9th graders | Double
10 | G10 | State, County, District, School | Count of registered 10th graders | Double
11 | G11 | State, County, District, School | Count of registered 11th graders | Double
12 | G12 | State, County, District, School | Count of registered 12th graders | Double
Total | Total | State, County, District, School | Total count of registered students.  Total may be different from aggregated total due to student redactions. | Double