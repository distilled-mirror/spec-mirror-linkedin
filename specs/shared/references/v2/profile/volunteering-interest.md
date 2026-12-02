# Volunteering Interest Fields - LinkedIn | Microsoft Learn

| Field Name | Sub-Field Name | Required | Description |
| --- | --- | --- | --- |
| supportedNonprofits |  | No | DEPRECATED. Use "selectedContactInterests" instead. Optional array of SupportedNonprofit. |
|  | companyId | No | A standardized referenced company URN. Refer here for more information. |
|  | companyName | Yes | Localizable company name. It is a [MultiLocaleString](../object-types#multilocalestring) object type. |
| supportedPredefinedCauses |  | No | An array of enum. Enum of predefined volunteering causes: <br>- animalRights<br>- artsAndCulture<br>- children<br>- civilRights<br>- economicEmpowerment<br>- education<br>- environment<br>- health<br>- humanRights<br>- humanitarianRelief<br>- politics<br>- povertyAlleviation<br>- scienceAndTechnology<br>- socialServices |
| supportedUserDefinedCauses |  | No | An array of user inputted string. Not currently used in any LinkedIn platform's UI. |