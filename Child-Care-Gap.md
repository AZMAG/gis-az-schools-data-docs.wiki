
Facility Capacity - spaces as reported from the facilities dataset received
Allocated Need - child care need that was able to be allocated to the capacity available within the service area.  Note this allocation crosses geographies within the service areas. 
Unused Capacity - capacity that may not be utilized due to lower need in the service area

| Field                  | Description                                                                                          |
|------------------------|------------------------------------------------------------------------------------------------------|
| Potential Need         | Unused Capacity - capacity that may not be utilized due to lower need in the service area            |
| Facility Capacity      | Child care slots offered by legally operated and state-recognized providers                          |
| Gap                    | Child Care Gap calculated for Geography (County, District, FTF Region, Legislative District)         |
| Percent Gap            | Percent Child Care Gap calculated for Geography (County, District, FTF Region, Legislative District) |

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
| Suppress         | Values that need to be suppressed or ommited from the viewer.  0 = Not Suppressed 1 = Suppressed                        | Short      |