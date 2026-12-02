# Organization Fields - LinkedIn | Microsoft Learn

| Field Name | Required | Description |
| --- | --- | --- |
| id | Yes | The unique identifier of the organization object. |
| description | No | Localizable description for the position held at the organization. It is a [MultiLocaleRichText](../object-types#multilocalerichtext) type. |
| endMonthYear | No | Month and year start date at the organization. It is a [Date](../object-types#date) type. Does not support "day" field. |
| name | No | Localizable name of the organization. It is a [MultiLocaleString](../object-types#multilocalestring) type. |
| occupation | No | Member's occupation when the course was completed. Referenced as either a standardized referenced company or school URN. |
| position | No | Localizable name of the position at the organization. It is a [MultiLocaleString](../object-types#multilocalestring) type. |
| startMonthYear | No | Start date for the certification. It is a [Date](../object-types#date) type. Does not support "day" field. |