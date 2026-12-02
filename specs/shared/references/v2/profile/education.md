# Profile Education Reference Schema - LinkedIn | Microsoft Learn

| Field Name | Sub-Field Name | Required | Description |
| --- | --- | --- | --- |
| id |  | Yes | The unique identifier of the education object. |
| activities |  | No | Localizable description of activities, societies, clubs, or sports teams the member participated in while attending this school. It is a [MultiLocaleString](../object-types#multilocalestring) type. |
| degreeName |  | No | Localizable degree attained at this school. It is a [MultiLocaleString](../object-types#multilocalestring) type. |
| endMonthYear |  | No | End date of the education. It is a [Date](../object-types#date) type. Does not support "day" and "month" field. |
| fieldsOfStudy |  | No | Degrees achieved in respective fields of study. |
|  | fieldOfStudyName | No | Localizable field of study or major. It is a [MultiLocaleString](../object-types#multilocalestring) type. |
| grade |  | No | Grade attained in the area of study. |
|  | grade | No | Localizable grade of the degree or major. It is a [MultiLocaleString](../object-types#multilocalestring) type. |
| memberRichContents |  | No | The list of [MemberRichContentUrn](../../../integrations/people/member-rich-content-api#member-rich-content-schema) associated with the education. Default to empty array. |
| notes |  | No | Localizable description for additional details about this education. It is a [MultiLocaleRichText](../object-types#multilocalerichtext) type. |
| organization |  | No | Organization URN used to represent a school. |
| program |  | No | Standardized referenced school program URN. |
| school |  | No | *Deprecated*. Please use `organization`. Standardized referenced School URN. |
| schoolName |  | No | Localizable school name. It is a [MultiLocaleString](../object-types#multilocalestring) type. |
| startMonthYear |  | No | Start date of the education. It is a [Date](../object-types#date) type. Does not support "day" and "month" field. |