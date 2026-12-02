# Honor Fields - LinkedIn | Microsoft Learn

| Field Name | Required | Description |
| --- | --- | --- |
| id | Yes | The unique identifier of the honor object. |
| description | No | Localizable description of the honor or award. It is a [MultiLocaleRichText](../object-types#multilocalerichtext) type. |
| issueDate | No | Month and year the honor or award was issued. It is a [Date](../object-types#date) type. Does not support "day" field. |
| issuer | No | Localizable entity that issued the honor or award. It is a [MultiLocaleString](../object-types#multilocalestring) type. |
| occupation | No | Member's occupation when the honor or award was completed. Referenced as either a standardized referenced company or school URN. |
| title | Yes | Localizable title of the honor or award. It is a [MultiLocaleString](../object-types#multilocalestring) type. |