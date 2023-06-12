
| Column Name      | Definition & Values                                                                                                     | Data Types |
|------------------|-------------------------------------------------------------------------------------------------------------------------|------------|
| EntityID         | The unique identifying number given to the entity type. This number should be unique and not duplicated in this column. | Double     |
| TypeID           |                                                                                                                         | Text,7     |
| EntityType       | Defines the entity type of the overall record. (Counties, Congressional, FTF, ReadOn, District, CDP, IP)                | Text, 25   |
| Name             |                                                                                                                         | Text, 100  |
| PotentialNeed    |  Unused Capacity - capacity that may not be utilized due to lower need in the service area                              | Double     |
| FacilityCapacity | Child care spaces offered by legally operated and state-recognized providers, spaces as reported from the facilities dataset received                                          | Double     |
| Gap              | Child Care Gap calculated for Geography                                                                                 | Double     |
| PCT_Gap          | Percent Child Care Gap calculated for Geography                                                                         | Double     |
| Suppress         | Values that need to be suppressed or omitted from the viewer. <ul><li> 0 = Not Suppressed</li><li> 1 = Suppressed </li></ul>                       | Short      |