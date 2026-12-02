# LinkedIn Brand Lift Testing Data Formats And Translations - LinkedIn | Microsoft Learn

Warning

**Deprecation Notice:** The Marketing Version 202601 (Marketing January 2026) will be sunset on January 15, 2027. We recommend that you migrate to the latest [versioned APIs](../../../versioning) to avoid disruptions. For information on all the supported versions, refer to the [migrations](../../migrations#api-migration-status) documentation. If you haven’t yet migrated and have questions, submit a request on the [LinkedIn Developer Support Portal](https://www.linkedin.com/help/linkedin/ask/dsapi).

## Allowed Industry Group Urns

| URN | Industry Group | Example Industries |
| --- | --- | --- |
| urn:li:industryGroup:-9 | Unknown |  |
| urn:li:industryGroup:1 | Agriculture | Dairy, Farming, Fishery, Ranching |
| urn:li:industryGroup:2 | Arts | Arts and Crafts, Fine Art, Performing Arts, Photography |
| urn:li:industryGroup:3 | Construction | Building Materials, Construction |
| urn:li:industryGroup:4 | Consumer Goods | Apparel & Fashion, Consumer Electronics, Consumer Goods, Consumer Services, Cosmetics, Food & Beverages, Furniture, Luxury Goods & Jewelry, Sporting Goods, Tobacco, Wine, and Spirits |
| urn:li:industryGroup:5 | Corporate Services | Accounting, Business Supplies and Equipment, Environmental Services, Events Services, Executive Office, Facilities ServicesHuman Resources, Information ServicesManagement Consulting, Outsourcing/Offshoring, Professional Training & Coaching, Security, and Investigations, Staffing and Recruiting |
| urn:li:industryGroup:6 | Education | E-Learning, Education Management, Higher Education, Primary/Secondary Education, Research |
| urn:li:industryGroup:7 | Finance | Banking, Capital Markets, Financial Services, Insurance, Investment Banking, Investment Management, Venture Capital & Private Equity |
| urn:li:industryGroup:8 | Software & IT Services | Computer & Network Security, Computer Software, Information Technology and Services, Internet |
| urn:li:industryGroup:9 | Legal | Alternative Dispute Resolution, Law Practice, Legal Services |
| urn:li:industryGroup:10 | Manufacturing | Automotive, Aviation & Aerospace, Chemicals, Defense & Space, Electrical/Electronic Manufacturing, Food Production, Glass, Ceramics & Concrete, Industrial Automation, MachineryMechanical or Industrial Engineering, Packaging, and Containers, Paper & Forest Products, Plastics, Railroad Manufacture, Renewables & Environment, Shipbuilding, Textiles |
| urn:li:industryGroup:11 | Media & Communications | Market Research, Marketing, and Advertising, Newspapers, Online Media, Printing, Public Relations and Communications, Publishing, Translation, and Localization, Writing and Editing |
| urn:li:industryGroup:12 | Health Care | Biotechnology, Hospital & Health Care, Medical Devices, Medical Practice, Mental Health Care, Pharmaceuticals, Veterinary |
| urn:li:industryGroup:13 | Nonprofit | Civic & Social Organization, Fund-Raising, Individual & Family Services, International Trade and Development, Libraries, Museums, and Institutions, Nonprofit Organization Management, Philanthropy, Program Development, Religious Institutions, Think Tanks |
| urn:li:industryGroup:14 | Recreation & Travel | Airlines/Aviation, Gambling & Casinos, Hospitality, Leisure, Travel & Tourism, Recreational Facilities and Services, Restaurants, Sports |
| urn:li:industryGroup:15 | Transportation & Logistics | Import and Export, Logistics, and Supply Chain, Maritime, Package/Freight Delivery, Transportation/Trucking/Railroad, Warehousing |
| urn:li:industryGroup:16 | Energy & Mining | Mining & Metals, Oil & Energy, Utilities |
| urn:li:industryGroup:17 | Design | Architecture & Planning, Design, Graphic Design |
| urn:li:industryGroup:18 | Entertainment | Animation, Broadcast Media, Computer Games, Entertainment, Media Production, Motion Pictures and Film, Music |
| urn:li:industryGroup:19 | Hardware & Networking | Computer Hardware, Computer Networking, Nanotechnology, Semiconductors, Telecommunications, Wireless |
| urn:li:industryGroup:20 | Public Administration | Government Administration, Government Relations, International Affairs, Judiciary, Legislative Office, Political Organization, Public Policy |
| urn:li:industryGroup:21 | Public Safety | Law Enforcement, Military, Public Safety |
| urn:li:industryGroup:22 | Real Estate | Commercial Real Estate, Real Estate |
| urn:li:industryGroup:23 | Wellness & Fitness | Alternative Medicine, Health, Wellness, and Fitness |
| urn:li:industryGroup:24 | Retail | Retail, Supermarkets, Wholesale |

## Allowed [GeoUrn](../../../../dma/pages-data-portability/taxonomy/geo)

| name | URN |
| --- | --- |
| Africa | urn:li:geo:103537801 |
| Antarctica | urn:li:geo:103455181 |
| Asia | urn:li:geo:102393603 |
| Europe | urn:li:geo:100506914 |
| Latin America (South America) | urn:li:geo:104514572 |
| North America | urn:li:geo:102221843 |
| Oceania (Australasia, Melanesia, Micronesia, and Polynesia) | urn:li:geo:100506852 |

## Translated Questions

What we show to users depending on the Locale selected for the Brand Lift Test

### AWARENESS Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | Have you heard of {0}? |
| es\_ES | ¿Te suena {0}? |
| ro\_RO | Ați auzit de {0}? |
| ru\_RU | Слышали ли вы о {0}? |
| th\_TH | คุณเคยได้ยินเกี่ยวกับ {0} หรือไม่ |
| it\_IT | Hai sentito parlare di {0}? |
| ko\_KR | {0}을/를 들어보셨나요? |
| tr\_TR | {0} ile ilgili bir şey duydunuz mu? |
| in\_ID | Pernahkah Anda mendengar tentang {0}? |
| sv\_SE | Har du hört talas om {0}? |
| nl\_NL | Heb je er wel eens van {0} gehoord? |
| pl\_PL | Czy słyszałeś(-aś) o {0}? |
| zh\_CN | 您听说过{0}吗？ |
| da\_DK | Har du hørt om {0}? |
| fr\_FR | Avez-vous entendu parler de {0} ? |
| no\_NO | Har du hørt {0} om? |
| de\_DE | Haben Sie schon von {0} gehört? |
| ja\_JP | {0}のことを聞いたことがありますか? |
| zh\_TW | 您聽過{0}嗎？ |
| pt\_BR | Você já ouviu falar de {0}? |
| tl\_PH | Narinig mo ba ang {0}? |
| ms\_MY | Adakah anda tahu tentang {0}? |
| cs\_CZ | Už jste slyšeli o {0}? |

### AWARENESS Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| YES | en\_US | True | Yes |
|  | es\_ES |  | Sí |
|  | ro\_RO |  | Da |
|  | ru\_RU |  | Да |
|  | th\_TH |  | เคย |
|  | it\_IT |  | Sì |
|  | ko\_KR |  | 네 |
|  | tr\_TR |  | Evet |
|  | in\_ID |  | Ya |
|  | sv\_SE |  | Ja |
|  | nl\_NL |  | Ja |
|  | pl\_PL |  | Tak |
|  | zh\_CN |  | 是 |
|  | da\_DK |  | Ja |
|  | fr\_FR |  | Oui |
|  | no\_NO |  | Ja |
|  | de\_DE |  | Ja |
|  | ja\_JP |  | はい |
|  | zh\_TW |  | 是 |
|  | pt\_BR |  | Sim |
|  | tl\_PH |  | Oo |
|  | ms\_MY |  | Ya |
|  | cs\_CZ |  | Ano |
| NO | en\_US | False | No |
|  | es\_ES |  | No |
|  | ro\_RO |  | Nu |
|  | ru\_RU |  | Нет |
|  | th\_TH |  | ไม่เคย |
|  | it\_IT |  | No |
|  | ko\_KR |  | 아니요 |
|  | tr\_TR |  | Hayır |
|  | in\_ID |  | Tidak |
|  | sv\_SE |  | Nej |
|  | nl\_NL |  | Nee |
|  | pl\_PL |  | Nie |
|  | zh\_CN |  | 否 |
|  | da\_DK |  | Nej |
|  | fr\_FR |  | Non |
|  | no\_NO |  | Nei |
|  | de\_DE |  | Nein |
|  | ja\_JP |  | いいえ |
|  | zh\_TW |  | 否 |
|  | pt\_BR |  | Não |
|  | tl\_PH |  | Hindi |
|  | ms\_MY |  | Tidak |
|  | cs\_CZ |  | Ne |
| NOT\_SURE | en\_US | False | Not sure |
|  | es\_ES |  | No estoy seguro |
|  | ro\_RO |  | Nu sunt sigur |
|  | ru\_RU |  | Затрудняюсь ответить |
|  | th\_TH |  | ไม่แน่ใจ |
|  | it\_IT |  | Non saprei |
|  | ko\_KR |  | 잘 모르겠습니다 |
|  | tr\_TR |  | Kararsızım |
|  | in\_ID |  | Kurang yakin |
|  | sv\_SE |  | Jag vet inte. |
|  | nl\_NL |  | Weet het niet |
|  | pl\_PL |  | Nie jestem pewien(pewna) |
|  | zh\_CN |  | 不确定 |
|  | da\_DK |  | Ikke sikker |
|  | fr\_FR |  | Je ne sais pas |
|  | no\_NO |  | Ikke sikker |
|  | de\_DE |  | Weiß nicht genau |
|  | ja\_JP |  | わからない |
|  | zh\_TW |  | 不確定 |
|  | pt\_BR |  | Não tenho certeza |
|  | tl\_PH |  | Hindi sigurado |
|  | ms\_MY |  | Tidak pasti |
|  | cs\_CZ |  | Nevím |

### CONSIDERATION Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | How likely are you to consider {0} for your next purchase? |
| es\_ES | ¿Qué probabilidad hay de que te plantees comprar {0}? |
| ro\_RO | Cât este de probabil să luați în considerare {0} pentru următoarea achiziție? |
| ru\_RU | Какова вероятность того, что вы рассмотрите {0} как вариант при следующей покупке? |
| th\_TH | มีแนวโน้มมากน้อยเพียงใดที่คุณจะพิจารณา {0} สำหรับการซื้อครั้งต่อไป |
| it\_IT | Quanto è probabile che tu consideri di acquistare {0}? |
| ko\_KR | 다음 구매 시 {0}을/를 또 고려하시겠어요? |
| tr\_TR | Sonraki satın alma sürecinizde {0} almayı düşünür müsünüz? |
| in\_ID | Seberapa besar kemungkinan Anda mempertimbangkan {0} untuk pembelian berikutnya? |
| sv\_SE | Hur sannolikt är det att du överväger {0} nästa gång du handlar? |
| nl\_NL | Hoe waarschijnlijk bent u te overwegen {0} voor uw volgende aankoop? |
| pl\_PL | Jak prawdopodobne jest, że weźmiesz pod uwagę {0} jako następny zakup? |
| zh\_CN | 您下次购买时考虑{0}的可能性有多大？ |
| da\_DK | Hvor sandsynligt er det, at du vil overveje {0} til dit næste køb? |
| fr\_FR | Quelle est la probabilité que vous achetiez {0} prochainement ? |
| no\_NO | Hvor sannsynlig er det at du vurderer {0} for ditt neste kjøp? |
| de\_DE | Wie wahrscheinlich ist es, dass Sie {0} bei Ihrem nächsten Einkauf in Betracht ziehen? |
| ja\_JP | 次回購入する際に{0}を検討する可能性は、次のうちどれですか? |
| zh\_TW | 您下次購買時考慮{0}的可能性有多大？ |
| pt\_BR | Qual é a probabilidade de você considerar {0} para sua próxima compra? |
| tl\_PH | Gaano mo kalamang na ikonsidera ang {0} para sa susunod mong pagbili? |
| ms\_MY | Apakah kemungkinan anda mempertimbangkan {0} untuk pembelian anda yang seterusnya? |
| cs\_CZ | Myslíte si, že si {0} příště zakoupíte? |

### CONSIDERATION Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| VERY\_LIKELY | en\_US | True | Very likely |
|  | es\_ES |  | Muy probable |
|  | ro\_RO |  | Foarte probabil |
|  | ru\_RU |  | Весьма вероятно |
|  | th\_TH |  | มีแนวโน้มมาก |
|  | it\_IT |  | Molto probabile |
|  | ko\_KR |  | 가능성 매우 큼 |
|  | tr\_TR |  | Büyük olasılıkla |
|  | in\_ID |  | Sangat mungkin |
|  | sv\_SE |  | Mycket sannolikt |
|  | nl\_NL |  | Zeer waarschijnlijk |
|  | pl\_PL |  | Bardzo prawdopodobne |
|  | zh\_CN |  | 很有可能 |
|  | da\_DK |  | Meget sandsynligt |
|  | fr\_FR |  | Très probable |
|  | no\_NO |  | Svært sannsynlig |
|  | de\_DE |  | Sehr wahrscheinlich |
|  | ja\_JP |  | 可能性は非常に高い |
|  | zh\_TW |  | 很有可能 |
|  | pt\_BR |  | Muito provável |
|  | tl\_PH |  | Talagang malamang |
|  | ms\_MY |  | Amat mungkin |
|  | cs\_CZ |  | Určitě ano |
| SOMEWHAT\_LIKELY | en\_US | True | Somewhat likely |
|  | es\_ES |  | Algo probable |
|  | ro\_RO |  | Oarecum probabil |
|  | ru\_RU |  | Вполне вероятно |
|  | th\_TH |  | ค่อนข้างมีแนวโน้ม |
|  | it\_IT |  | Abbastanza probabile |
|  | ko\_KR |  | 가능성 높음 |
|  | tr\_TR |  | Belki |
|  | in\_ID |  | Agak mungkin |
|  | sv\_SE |  | Ganska sannolikt |
|  | nl\_NL |  | Enigszins waarschijnlijk |
|  | pl\_PL |  | Dość prawdopodobne |
|  | zh\_CN |  | 有可能 |
|  | da\_DK |  | Sandsynligt |
|  | fr\_FR |  | Assez probable |
|  | no\_NO |  | Noe sannsynlig |
|  | de\_DE |  | Eher wahrscheinlich |
|  | ja\_JP |  | どちらかと言えば可能性は高い |
|  | zh\_TW |  | 有點可能 |
|  | pt\_BR |  | Relativamente provável |
|  | tl\_PH |  | Medyo malamang |
|  | ms\_MY |  | Agak mungkin |
|  | cs\_CZ |  | Spíše ano |
| NEUTRAL | en\_US | False | Neutral |
|  | es\_ES |  | Neutro |
|  | ro\_RO |  | Neutru |
|  | ru\_RU |  | Нейтрально |
|  | th\_TH |  | เป็นกลาง |
|  | it\_IT |  | Neutrale |
|  | ko\_KR |  | 중립 |
|  | tr\_TR |  | Nötr |
|  | in\_ID |  | Biasa saja |
|  | sv\_SE |  | Neutral |
|  | nl\_NL |  | Neutraal |
|  | pl\_PL |  | Neutralnie |
|  | zh\_CN |  | 中立 |
|  | da\_DK |  | Neutral |
|  | fr\_FR |  | Neutre |
|  | no\_NO |  | Nøytral |
|  | de\_DE |  | Neutral |
|  | ja\_JP |  | 普通 |
|  | zh\_TW |  | 還好 |
|  | pt\_BR |  | Neutra |
|  | tl\_PH |  | Katamtaman |
|  | ms\_MY |  | Neutral |
|  | cs\_CZ |  | Neutrálně |
| SOMEWHAT\_UNLIKELY | en\_US | False | Somewhat unlikely |
|  | es\_ES |  | Bastante improbable |
|  | ro\_RO |  | Oarecum improbabil |
|  | ru\_RU |  | Маловероятно |
|  | th\_TH |  | มีแนวโน้มค่อนข้างน้อย |
|  | it\_IT |  | Abbastanza improbabile |
|  | ko\_KR |  | 가능성 있음 |
|  | tr\_TR |  | Sanmıyorum |
|  | in\_ID |  | Agak tidak mungkin |
|  | sv\_SE |  | Ganska osannolikt |
|  | nl\_NL |  | Enigszins onwaarschijnlijk |
|  | pl\_PL |  | Mało prawdopodobne |
|  | zh\_CN |  | 不太可能 |
|  | da\_DK |  | Usandsynligt |
|  | fr\_FR |  | Assez improbable |
|  | no\_NO |  | Noe usannsynlig |
|  | de\_DE |  | Eher unwahrscheinlich |
|  | ja\_JP |  | どちらかと言えば可能性は低い |
|  | zh\_TW |  | 有點不可能 |
|  | pt\_BR |  | Relativamente improvável |
|  | tl\_PH |  | Medyo hindi malamang |
|  | ms\_MY |  | Agak tidak mungkin |
|  | cs\_CZ |  | Spíše ne |
| VERY\_UNLIKELY | en\_US | False | Very unlikely |
|  | es\_ES |  | Muy improbable |
|  | ro\_RO |  | Foarte improbabil |
|  | ru\_RU |  | Очень маловероятно |
|  | th\_TH |  | ไม่มีแนวโน้มเลย |
|  | it\_IT |  | Molto improbabile |
|  | ko\_KR |  | 가능성 매우 낮음 |
|  | tr\_TR |  | Çok düşük bir ihtimal |
|  | in\_ID |  | Sangat tidak mungkin |
|  | sv\_SE |  | Mycket osannolikt |
|  | nl\_NL |  | Zeer onwaarschijnlijk |
|  | pl\_PL |  | Nieprawdopodobne |
|  | zh\_CN |  | 完全不可能 |
|  | da\_DK |  | Meget usandsynligt |
|  | fr\_FR |  | Très peu probable |
|  | no\_NO |  | Svært usannsynlig |
|  | de\_DE |  | Sehr unwahrscheinlich |
|  | ja\_JP |  | 可能性は非常に低い |
|  | zh\_TW |  | 不太可能 |
|  | pt\_BR |  | Muito improvável |
|  | tl\_PH |  | Napaka malamang na hindi |
|  | ms\_MY |  | Amat tidak mungkin |
|  | cs\_CZ |  | Určitě ne |

### FAMILIARITY Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | How familiar are you with {0}? |
| es\_ES | ¿Cuánto conoces {0}? |
| ro\_RO | Cât sunteți de familiarizat(ă) cu {0}? |
| ru\_RU | Насколько вы осведомлены о {0}? |
| th\_TH | คุณคุ้นเคยกับ {0} เพียงใด |
| it\_IT | Conosci bene {0} ? |
| ko\_KR | {0}을/를 잘 아시나요? |
| tr\_TR | {0} ile ilgili ne kadar bilgi sahibisiniz? |
| in\_ID | Seberapa familiar Anda dengan {0}? |
| sv\_SE | Hur väl känner du till {0}? |
| nl\_NL | Hoe vertrouwd ben je {0} met? |
| pl\_PL | Jak dobrze znasz {0}? |
| zh\_CN | 您对{0}的熟悉程度如何？ |
| da\_DK | Hvor bekendt er du med {0}? |
| fr\_FR | Connaissez-vous {0} ? |
| no\_NO | Hvor kjent er du med {0}? |
| de\_DE | Wie gut kennen Sie {0}? |
| ja\_JP | {0}のことをどの程度知っていますか? |
| zh\_TW | 您有多熟悉{0}？ |
| pt\_BR | Você tem familiaridade com {0}? |
| tl\_PH | Gaano ka pamilyar sa {0}? |
| ms\_MY | Sejauh manakah anda tahu tentang {0}? |
| cs\_CZ | Jak dobře znáte {0}? |

### FAMILIARITY Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| VERY\_FAMILIAR | en\_US | True | Very familiar |
|  | es\_ES |  | Mucho |
|  | ro\_RO |  | Foarte familiarizat(ă) |
|  | ru\_RU |  | Довольно осведомлен(а) |
|  | th\_TH |  | คุ้นเคยมาก |
|  | it\_IT |  | Sì, molto bene |
|  | ko\_KR |  | 매우 잘 안다 |
|  | tr\_TR |  | Çok iyi biliyorum |
|  | in\_ID |  | Sangat familiar |
|  | sv\_SE |  | Mycket väl |
|  | nl\_NL |  | Zeer vertrouwd |
|  | pl\_PL |  | Bardzo dobrze |
|  | zh\_CN |  | 非常熟悉 |
|  | da\_DK |  | Godt bekendt |
|  | fr\_FR |  | Très bien |
|  | no\_NO |  | Veldig kjent |
|  | de\_DE |  | Sehr gut |
|  | ja\_JP |  | 非常によく知っている |
|  | zh\_TW |  | 非常熟悉 |
|  | pt\_BR |  | Muito familiar |
|  | tl\_PH |  | Masyadong pamilya |
|  | ms\_MY |  | Amat tahu |
|  | cs\_CZ |  | Velmi dobře |
| SOMEWHAT\_FAMILIAR | en\_US | True | Somewhat familiar |
|  | es\_ES |  | Algo |
|  | ro\_RO |  | Oarecum familiarizat(ă) |
|  | ru\_RU |  | Осведомлен(а) |
|  | th\_TH |  | ค่อนข้างคุ้นเคย |
|  | it\_IT |  | Abbastanza bene |
|  | ko\_KR |  | 어느정도 안다 |
|  | tr\_TR |  | Biraz biliyorum |
|  | in\_ID |  | Agak familiar |
|  | sv\_SE |  | En del |
|  | nl\_NL |  | Redelijk bekend |
|  | pl\_PL |  | Dość dobrze |
|  | zh\_CN |  | 比较熟悉 |
|  | da\_DK |  | Bekendt |
|  | fr\_FR |  | Un peu |
|  | no\_NO |  | Litt kjent |
|  | de\_DE |  | Einigermaßen gut |
|  | ja\_JP |  | ある程度知っている |
|  | zh\_TW |  | 還算熟悉 |
|  | pt\_BR |  | Relativamente familiar |
|  | tl\_PH |  | Medyo pamilyar |
|  | ms\_MY |  | Agak tahu |
|  | cs\_CZ |  | Trochu |
| ONLY\_HEARD\_THE\_NAME | en\_US | False | I've only heard the name |
|  | es\_ES |  | Me suena el nombre |
|  | ro\_RO |  | Am auzit doar de nume |
|  | ru\_RU |  | Я только слышал(а) название |
|  | th\_TH |  | เคยได้ยินแค่ชื่อ |
|  | it\_IT |  | Ne ho sentito parlare |
|  | ko\_KR |  | 이름만 들어봤다 |
|  | tr\_TR |  | Sadece adını duydum |
|  | in\_ID |  | Hanya pernah mendengar namanya |
|  | sv\_SE |  | Jag har bara hört namnet |
|  | nl\_NL |  | Ik heb alleen de naam gehoord. |
|  | pl\_PL |  | Znam tylko nazwę |
|  | zh\_CN |  | 略有耳闻 |
|  | da\_DK |  | Jeg har kun hørt navnet |
|  | fr\_FR |  | Je ne connais que le nom |
|  | no\_NO |  | Jeg har bare hørt navnet |
|  | de\_DE |  | Ich habe nur den Namen gehört |
|  | ja\_JP |  | 名前は聞いたことがある |
|  | zh\_TW |  | 我只聽說過這個名稱 |
|  | pt\_BR |  | Eu só ouvi o nome |
|  | tl\_PH |  | Narinig ko na lang ang pangalan |
|  | ms\_MY |  | Saya hanya pernah mendengar namanya |
|  | cs\_CZ |  | Jen jsem o tom slyšel(a) |
| NOT\_AT\_ALL\_FAMILIAR | en\_US | False | Not at all familiar |
|  | es\_ES |  | Nada |
|  | ro\_RO |  | Nu sunt deloc familiarizat |
|  | ru\_RU |  | Совсем не осведомлен(а) |
|  | th\_TH |  | ไม่คุ้นเลย |
|  | it\_IT |  | No |
|  | ko\_KR |  | 전혀 모르겠다 |
|  | tr\_TR |  | Pek bilmiyorum |
|  | in\_ID |  | Sama sekali tidak familiar |
|  | sv\_SE |  | Känner inte till |
|  | nl\_NL |  | Helemaal niet bekend |
|  | pl\_PL |  | Nie znam w ogóle |
|  | zh\_CN |  | 一点也不熟悉 |
|  | da\_DK |  | Slet ikke bekendt |
|  | fr\_FR |  | Pas du tout |
|  | no\_NO |  | Ikke kjent i det hele tatt |
|  | de\_DE |  | Überhaupt nicht gut |
|  | ja\_JP |  | まったく知らない |
|  | zh\_TW |  | 一點也不熟悉 |
|  | pt\_BR |  | Nem um pouco familiar |
|  | tl\_PH |  | Hindi talaga pamilyar |
|  | ms\_MY |  | Langsung tidak tahu |
|  | cs\_CZ |  | Vůbec |

### FAVORABILITY Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | How favorably do you view {0}? |
| es\_ES | ¿Qué te parece {0}? |
| ro\_RO | Cât de favorabil vedeți {0}? |
| ru\_RU | Как вы относитесь к {0}? |
| th\_TH | คุณรู้สึกชื่นชอบ {0} มากน้อยเพียงใด |
| it\_IT | Vedi {0} in modo favorevole? |
| ko\_KR | {0}에 대한 호감도는? |
| tr\_TR | {0} ile ilgili düşünceleriniz ne kadar olumlu? |
| in\_ID | Seberapa suka Anda dengan {0}? |
| sv\_SE | Hur positivt ser du på {0}? |
| nl\_NL | Hoe gunstig ziet u? {0} |
| pl\_PL | Jak postrzegasz {0}? |
| zh\_CN | 您对{0}的喜欢程度如何？ |
| da\_DK | Hvad synes du om {0}? |
| fr\_FR | Que pensez-vous de {0}? |
| no\_NO | Hvor gunstig ser du på {0}? |
| de\_DE | Wie günstig sehen Sie {0}? |
| ja\_JP | {0}に対してどれくらい好感度を持っていますか? |
| zh\_TW | 您有多看好{0}？ |
| pt\_BR | Qual sua opinião sobre {0}? |
| tl\_PH | Gaano ka pumapabor matingnan ang {0}? |
| ms\_MY | Apakah pendapat anda mengenai {0}? |
| cs\_CZ | Jak vnímáte {0}? |

### FAVORABILITY Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| VERY\_FAVORABLE | en\_US | True | Very favorable |
|  | es\_ES |  | Muy favorable |
|  | ro\_RO |  | Foarte favorabil |
|  | ru\_RU |  | Очень хорошо |
|  | th\_TH |  | ชื่นชอบมาก |
|  | it\_IT |  | Molto favorevole |
|  | ko\_KR |  | 매우 호감 |
|  | tr\_TR |  | Çok olumlu |
|  | in\_ID |  | Sangat suka |
|  | sv\_SE |  | Mycket positivt |
|  | nl\_NL |  | Zeer gunstig |
|  | pl\_PL |  | Bardzo korzystne |
|  | zh\_CN |  | 非常喜欢 |
|  | da\_DK |  | Meget positiv |
|  | fr\_FR |  | J’aime beaucoup |
|  | no\_NO |  | Svært gunstig |
|  | de\_DE |  | Sehr günstig |
|  | ja\_JP |  | 非常に好き |
|  | zh\_TW |  | 非常看好 |
|  | pt\_BR |  | Muito favorável |
|  | tl\_PH |  | Masyadong pabor |
|  | ms\_MY |  | Amat baik |
|  | cs\_CZ |  | Velmi pozitivně |
| SOMEWHAT\_FAVORABLE | en\_US | True | Somewhat favorable |
|  | es\_ES |  | Algo favorable |
|  | ro\_RO |  | Oarecum favorabil |
|  | ru\_RU |  | Хорошо |
|  | th\_TH |  | ค่อนข้างชอบ |
|  | it\_IT |  | Abbastanza favorevole |
|  | ko\_KR |  | 어느정도 호감 |
|  | tr\_TR |  | Biraz olumlu |
|  | in\_ID |  | Agak suka |
|  | sv\_SE |  | Lite positivt |
|  | nl\_NL |  | Enigszins gunstig |
|  | pl\_PL |  | Dość korzystnie |
|  | zh\_CN |  | 比较喜欢 |
|  | da\_DK |  | Positiv |
|  | fr\_FR |  | J’aime un peu |
|  | no\_NO |  | Noe gunstig |
|  | de\_DE |  | Etwas günstig |
|  | ja\_JP |  | どちらかと言えば好き |
|  | zh\_TW |  | 有點看好 |
|  | pt\_BR |  | Relativamente favorável |
|  | tl\_PH |  | Medyo pabor |
|  | ms\_MY |  | Agak baik |
|  | cs\_CZ |  | Spíše pozitivně |
| NEUTRAL | en\_US | False | Neutral |
|  | es\_ES |  | Neutro |
|  | ro\_RO |  | Neutru |
|  | ru\_RU |  | Нейтрально |
|  | th\_TH |  | เป็นกลาง |
|  | it\_IT |  | Neutrale |
|  | ko\_KR |  | 중립 |
|  | tr\_TR |  | Nötr |
|  | in\_ID |  | Biasa saja |
|  | sv\_SE |  | Neutral |
|  | nl\_NL |  | Neutraal |
|  | pl\_PL |  | Neutralnie |
|  | zh\_CN |  | 中立 |
|  | da\_DK |  | Neutral |
|  | fr\_FR |  | Neutre |
|  | no\_NO |  | Nøytral |
|  | de\_DE |  | Neutral |
|  | ja\_JP |  | 普通 |
|  | zh\_TW |  | 還好 |
|  | pt\_BR |  | Neutra |
|  | tl\_PH |  | Katamtaman |
|  | ms\_MY |  | Neutral |
|  | cs\_CZ |  | Neutrálně |
| SOMEWHAT\_UNFAVORABLE | en\_US | False | Somewhat unfavorable |
|  | es\_ES |  | Algo desfavorable |
|  | ro\_RO |  | Oarecum nefavorabil |
|  | ru\_RU |  | Отрицательно |
|  | th\_TH |  | ค่อนข้างไม่ชอบ |
|  | it\_IT |  | Abbastanza sfavorevole |
|  | ko\_KR |  | 다소 비호감 |
|  | tr\_TR |  | Biraz olumsuz |
|  | in\_ID |  | Agak tidak suka |
|  | sv\_SE |  | Lite negativt |
|  | nl\_NL |  | Enigszins ongunstig |
|  | pl\_PL |  | Dość niekorzystnie |
|  | zh\_CN |  | 不太喜欢 |
|  | da\_DK |  | Negativ |
|  | fr\_FR |  | Je n’aime pas trop |
|  | no\_NO |  | Litt ugunstig |
|  | de\_DE |  | Etwas ungünstig |
|  | ja\_JP |  | どちらかと言えば嫌い |
|  | zh\_TW |  | 有點不看好 |
|  | pt\_BR |  | Relativamente desfavorável |
|  | tl\_PH |  | Medyo hindi pabor |
|  | ms\_MY |  | Agak tidak baik |
|  | cs\_CZ |  | Spíše negativně |
| VERY\_UNFAVORABLE | en\_US | False | Very unfavorable |
|  | es\_ES |  | Muy desfavorable |
|  | ro\_RO |  | Foarte nefavorabil |
|  | ru\_RU |  | Очень отрицательно |
|  | th\_TH |  | ไม่ชอบเลย |
|  | it\_IT |  | Molto sfavorevole |
|  | ko\_KR |  | 매우 비호감 |
|  | tr\_TR |  | Çok olumsuz |
|  | in\_ID |  | Sangat tidak suka |
|  | sv\_SE |  | Mycket negativt |
|  | nl\_NL |  | Zeer ongunstig |
|  | pl\_PL |  | Bardzo niekorzystne |
|  | zh\_CN |  | 非常不喜欢 |
|  | da\_DK |  | Meget negativ |
|  | fr\_FR |  | Je n’aime pas du tout |
|  | no\_NO |  | Veldig ugunstig |
|  | de\_DE |  | Sehr ungünstig |
|  | ja\_JP |  | 非常に嫌い |
|  | zh\_TW |  | 非常不看好 |
|  | pt\_BR |  | Muito desfavorável |
|  | tl\_PH |  | Masyadong hindi pabor |
|  | ms\_MY |  | Amat tidak baik |
|  | cs\_CZ |  | Velmi negativně |

### RECALL Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | Do you recall seeing an ad for {0} online or on a mobile device in the last 7 days? |
| es\_ES | ¿Recuerdas haber visto un anuncio de {0} online o en un dispositivo móvil en los últimos 7 días? |
| ro\_RO | Vă amintiți să fi văzut o reclamă la {0} online sau pe un dispozitiv mobil în ultimele 7 zile? |
| ru\_RU | Видели ли вы рекламное объявление, связанное с {0}, в Интернете или на мобильном устройстве за последние 7 дней? |
| th\_TH | ในช่วง 7 วันที่ผ่านมา คุณเคยเห็นโฆษณาสำหรับ {0} ทางออนไลน์หรือบนโทรศัพท์บ้างหรือไม่ |
| it\_IT | Ti ricordi di aver visto un annuncio per {0} online o su un dispositivo mobile negli ultimi 7 giorni? |
| ko\_KR | 최근 7일 동안 온라인에서 {0} 광고를 본적이 있으세요? |
| tr\_TR | Son 7 gün içerisinde internette veya mobil cihazınızda {0} ile ilgili bir reklam gördüğünüzü hatırlıyor musunuz? |
| in\_ID | Apakah Anda ingat pernah melihat iklan untuk {0} online atau di perangkat seluler dalam 7 hari terakhir? |
| sv\_SE | Minns du att du har sett en annons för {0} online eller på en mobil enhet under de senaste 7 dagarna? |
| nl\_NL | Herinnert u zich het zien van een advertentie voor {0} online of op een mobiel apparaat in de afgelopen 7 dagen? |
| pl\_PL | Czy przypominasz sobie reklamę {0}, pokazaną online lub na urządzeniu mobilnym w ciągu ostatnich 7 dni? |
| zh\_CN | 在过去 7 天内，您是否记得在网上或移动设备上看到过{0}的广告？ |
| da\_DK | Kan du huske, at du har set en annonce for {0} online eller på en mobilenhed inden for de seneste 7 dage? |
| fr\_FR | Vous souvenez-vous avoir vu une annonce {0} en ligne ou sur un appareil mobile au cours des 7 derniers jours? |
| no\_NO | Har du sett en annonse for {0} på nett eller på en mobil enhet i løpet av de siste sju dagene? |
| de\_DE | Haben Sie in den letzten 7 Tagen eine Anzeige für {0} online oder auf einem mobilen Gerät gesehen? |
| ja\_JP | この7日間でオンラインまたはモバイルデバイスで{0}の広告を目にしましたか? |
| zh\_TW | 在過去 7 天中，您是否記得在網路或行動裝置上看過{0}的廣告？ |
| pt\_BR | Você se lembra de ter visto um anúncio de {0} online ou em um dispositivo móvel nos últimos 7 dias? |
| tl\_PH | Natatandaan mo bang nakita ang ad para sa {0} sa online o sa mobile device sa nakalipas na 7 araw? |
| ms\_MY | Adakah anda masih ingat iklan {0} yang dilihat dalam talian atau pada peranti mudah alih dalam tempoh 7 hari yang lalu? |
| cs\_CZ | Vzpomínáte si, že byste za posledních 7 dní viděli reklamu na {0} online nebo na mobilním zařízení? |

### RECALL Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| YES | en\_US | True | Yes |
|  | es\_ES |  | Sí |
|  | ro\_RO |  | Da |
|  | ru\_RU |  | Да |
|  | th\_TH |  | เคย |
|  | it\_IT |  | Sì |
|  | ko\_KR |  | 네 |
|  | tr\_TR |  | Evet |
|  | in\_ID |  | Ya |
|  | sv\_SE |  | Ja |
|  | nl\_NL |  | Ja |
|  | pl\_PL |  | Tak |
|  | zh\_CN |  | 是 |
|  | da\_DK |  | Ja |
|  | fr\_FR |  | Oui |
|  | no\_NO |  | Ja |
|  | de\_DE |  | Ja |
|  | ja\_JP |  | はい |
|  | zh\_TW |  | 是 |
|  | pt\_BR |  | Sim |
|  | tl\_PH |  | Oo |
|  | ms\_MY |  | Ya |
|  | cs\_CZ |  | Ano |
| NO | en\_US | False | No |
|  | es\_ES |  | No |
|  | ro\_RO |  | Nu |
|  | ru\_RU |  | Нет |
|  | th\_TH |  | ไม่เคย |
|  | it\_IT |  | No |
|  | ko\_KR |  | 아니요 |
|  | tr\_TR |  | Hayır |
|  | in\_ID |  | Tidak |
|  | sv\_SE |  | Nej |
|  | nl\_NL |  | Nee |
|  | pl\_PL |  | Nie |
|  | zh\_CN |  | 否 |
|  | da\_DK |  | Nej |
|  | fr\_FR |  | Non |
|  | no\_NO |  | Nei |
|  | de\_DE |  | Nein |
|  | ja\_JP |  | いいえ |
|  | zh\_TW |  | 否 |
|  | pt\_BR |  | Não |
|  | tl\_PH |  | Hindi |
|  | ms\_MY |  | Tidak |
|  | cs\_CZ |  | Ne |
| NOT\_SURE | en\_US | False | Not sure |
|  | es\_ES |  | No estoy seguro |
|  | ro\_RO |  | Nu sunt sigur |
|  | ru\_RU |  | Затрудняюсь ответить |
|  | th\_TH |  | ไม่แน่ใจ |
|  | it\_IT |  | Non saprei |
|  | ko\_KR |  | 잘 모르겠습니다 |
|  | tr\_TR |  | Kararsızım |
|  | in\_ID |  | Kurang yakin |
|  | sv\_SE |  | Jag vet inte. |
|  | nl\_NL |  | Weet het niet |
|  | pl\_PL |  | Nie jestem pewien(pewna) |
|  | zh\_CN |  | 不确定 |
|  | da\_DK |  | Ikke sikker |
|  | fr\_FR |  | Je ne sais pas |
|  | no\_NO |  | Ikke sikker |
|  | de\_DE |  | Weiß nicht genau |
|  | ja\_JP |  | わからない |
|  | zh\_TW |  | 不確定 |
|  | pt\_BR |  | Não tenho certeza |
|  | tl\_PH |  | Hindi sigurado |
|  | ms\_MY |  | Tidak pasti |
|  | cs\_CZ |  | Nevím |

### RECOMMENDATION Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | How likely are you to recommend {0} to someone else? |
| es\_ES | ¿Qué probabilidad hay de que recomiendes {0} a otra persona? |
| ro\_RO | Cât este de probabil să recomandați {0} altcuiva? |
| ru\_RU | Какова вероятность того, что вы порекомендуете {0} кому-либо? |
| th\_TH | มีแนวโน้มมากน้อยเพียงใดที่คุณจะแนะนำ {0} กับบุคคลอื่น |
| it\_IT | Quanto è probabile che tu raccomandi {0} ad altri? |
| ko\_KR | {0}을/를 다른 사람들에게 추천하시겠어요? |
| tr\_TR | Başka birine {0} kullanmayı tavsiye eder misiniz? |
| in\_ID | Seberapa besar kemungkinan Anda merekomendasikan {0} kepada orang lain? |
| sv\_SE | Hur sannolikt är det att du skulle rekommendera {0} till någon annan? |
| nl\_NL | Hoe waarschijnlijk is het dat je {0} iemand anders aanbeveelt? |
| pl\_PL | Jak prawdopodobne jest, że polecisz {0} komuś innemu? |
| zh\_CN | 您向别人推荐{0}的可能性有多大？ |
| da\_DK | Hvor sandsynligt er det, at du vil anbefale {0} til en anden? |
| fr\_FR | Quelle est la probabilité que vous recommandiez {0} à quelqu’un d’autre ? |
| no\_NO | Hvor sannsynlig er det at du vil anbefale {0} til noen andre? |
| de\_DE | Wie wahrscheinlich ist es, dass Sie {0} jemand anderem empfehlen? |
| ja\_JP | あなたが{0}を他の人に勧める可能性は、次のうちどれですか? |
| zh\_TW | 你向別人推薦{0}的可能性有多大？ |
| pt\_BR | Qual é a probabilidade de você recomendar {0} a outra pessoa? |
| tl\_PH | Gaano kalamang na irekomenda mo ang {0} sa mga tao? |
| ms\_MY | Apakah kemungkinan anda mengesyorkan {0} kepada orang lain? |
| cs\_CZ | Myslíte si, že {0} někomu doporučíte? |

### RECOMMENDATION Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| VERY\_LIKELY | en\_US | True | Very likely |
|  | es\_ES |  | Muy probable |
|  | ro\_RO |  | Foarte probabil |
|  | ru\_RU |  | Весьма вероятно |
|  | th\_TH |  | มีแนวโน้มมาก |
|  | it\_IT |  | Molto probabile |
|  | ko\_KR |  | 가능성 매우 큼 |
|  | tr\_TR |  | Büyük olasılıkla |
|  | in\_ID |  | Sangat mungkin |
|  | sv\_SE |  | Mycket sannolikt |
|  | nl\_NL |  | Zeer waarschijnlijk |
|  | pl\_PL |  | Bardzo prawdopodobne |
|  | zh\_CN |  | 很有可能 |
|  | da\_DK |  | Meget sandsynligt |
|  | fr\_FR |  | Très probable |
|  | no\_NO |  | Svært sannsynlig |
|  | de\_DE |  | Sehr wahrscheinlich |
|  | ja\_JP |  | 可能性は非常に高い |
|  | zh\_TW |  | 很有可能 |
|  | pt\_BR |  | Muito provável |
|  | tl\_PH |  | Talagang malamang |
|  | ms\_MY |  | Amat mungkin |
|  | cs\_CZ |  | Určitě ano |
| SOMEWHAT\_LIKELY | en\_US | True | Somewhat likely |
|  | es\_ES |  | Algo probable |
|  | ro\_RO |  | Oarecum probabil |
|  | ru\_RU |  | Вполне вероятно |
|  | th\_TH |  | ค่อนข้างมีแนวโน้ม |
|  | it\_IT |  | Abbastanza probabile |
|  | ko\_KR |  | 가능성 높음 |
|  | tr\_TR |  | Belki |
|  | in\_ID |  | Agak mungkin |
|  | sv\_SE |  | Ganska sannolikt |
|  | nl\_NL |  | Enigszins waarschijnlijk |
|  | pl\_PL |  | Dość prawdopodobne |
|  | zh\_CN |  | 有可能 |
|  | da\_DK |  | Sandsynligt |
|  | fr\_FR |  | Assez probable |
|  | no\_NO |  | Noe sannsynlig |
|  | de\_DE |  | Eher wahrscheinlich |
|  | ja\_JP |  | どちらかと言えば可能性は高い |
|  | zh\_TW |  | 有點可能 |
|  | pt\_BR |  | Relativamente provável |
|  | tl\_PH |  | Medyo malamang |
|  | ms\_MY |  | Agak mungkin |
|  | cs\_CZ |  | Spíše ano |
| NEUTRAL | en\_US | False | Neutral |
|  | es\_ES |  | Neutro |
|  | ro\_RO |  | Neutru |
|  | ru\_RU |  | Нейтрально |
|  | th\_TH |  | เป็นกลาง |
|  | it\_IT |  | Neutrale |
|  | ko\_KR |  | 중립 |
|  | tr\_TR |  | Nötr |
|  | in\_ID |  | Biasa saja |
|  | sv\_SE |  | Neutral |
|  | nl\_NL |  | Neutraal |
|  | pl\_PL |  | Neutralnie |
|  | zh\_CN |  | 中立 |
|  | da\_DK |  | Neutral |
|  | fr\_FR |  | Neutre |
|  | no\_NO |  | Nøytral |
|  | de\_DE |  | Neutral |
|  | ja\_JP |  | 普通 |
|  | zh\_TW |  | 還好 |
|  | pt\_BR |  | Neutra |
|  | tl\_PH |  | Katamtaman |
|  | ms\_MY |  | Neutral |
|  | cs\_CZ |  | Neutrálně |
| SOMEWHAT\_UNLIKELY | en\_US | False | Somewhat unlikely |
|  | es\_ES |  | Bastante improbable |
|  | ro\_RO |  | Oarecum improbabil |
|  | ru\_RU |  | Маловероятно |
|  | th\_TH |  | มีแนวโน้มค่อนข้างน้อย |
|  | it\_IT |  | Abbastanza improbabile |
|  | ko\_KR |  | 가능성 있음 |
|  | tr\_TR |  | Sanmıyorum |
|  | in\_ID |  | Agak tidak mungkin |
|  | sv\_SE |  | Ganska osannolikt |
|  | nl\_NL |  | Enigszins onwaarschijnlijk |
|  | pl\_PL |  | Mało prawdopodobne |
|  | zh\_CN |  | 不太可能 |
|  | da\_DK |  | Usandsynligt |
|  | fr\_FR |  | Assez improbable |
|  | no\_NO |  | Noe usannsynlig |
|  | de\_DE |  | Eher unwahrscheinlich |
|  | ja\_JP |  | どちらかと言えば可能性は低い |
|  | zh\_TW |  | 有點不可能 |
|  | pt\_BR |  | Relativamente improvável |
|  | tl\_PH |  | Medyo hindi malamang |
|  | ms\_MY |  | Agak tidak mungkin |
|  | cs\_CZ |  | Spíše ne |
| VERY\_UNLIKELY | en\_US | False | Very unlikely |
|  | es\_ES |  | Muy improbable |
|  | ro\_RO |  | Foarte improbabil |
|  | ru\_RU |  | Очень маловероятно |
|  | th\_TH |  | ไม่มีแนวโน้มเลย |
|  | it\_IT |  | Molto improbabile |
|  | ko\_KR |  | 가능성 매우 낮음 |
|  | tr\_TR |  | Çok düşük bir ihtimal |
|  | in\_ID |  | Sangat tidak mungkin |
|  | sv\_SE |  | Mycket osannolikt |
|  | nl\_NL |  | Zeer onwaarschijnlijk |
|  | pl\_PL |  | Nieprawdopodobne |
|  | zh\_CN |  | 完全不可能 |
|  | da\_DK |  | Meget usandsynligt |
|  | fr\_FR |  | Très peu probable |
|  | no\_NO |  | Svært usannsynlig |
|  | de\_DE |  | Sehr unwahrscheinlich |
|  | ja\_JP |  | 可能性は非常に低い |
|  | zh\_TW |  | 不太可能 |
|  | pt\_BR |  | Muito improvável |
|  | tl\_PH |  | Napaka malamang na hindi |
|  | ms\_MY |  | Amat tidak mungkin |
|  | cs\_CZ |  | Určitě ne |

### EMPLOYER\_FAMILIARITY Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | How familiar are you with {0} as an employer? |
| es\_ES | ¿Conoces a {0} como empresa donde trabajar? |
| ro\_RO | Cât de bine cunoașteți pe {0} în calitate de angajator? |
| ru\_RU | Насколько хорошо вы знаете компанию {0} в качестве работодателя? |
| th\_TH | คุณคุ้นเคยกับ{0} ในฐานะนายจ้างมากน้อยเพียงใด |
| it\_IT | Conosci bene {0} come datore di lavoro? |
| ko\_KR | 고용주로서 {0}을(를) 잘 아시나요? |
| tr\_TR | {0} şirketini işveren olarak ne kadar tanıyorsunuz? |
| in\_ID | Seberapa familier Anda dengan {0} sebagai penyedia kerja? |
| sv\_SE | Hur väl känner du till {0} som arbetsgivare? |
| nl\_NL | Hoe bekend bent u met {0} als werkgever? |
| pl\_PL | Jak dobrze znasz {0} w roli pracodawcy? |
| zh\_CN | 您对{0}作为雇主的熟悉程度如何？ |
| da\_DK | Hvor bekendt er du med {0} som arbejdsgiver? |
| fr\_FR | Connaissez-vous {0} en tant qu’employeur ? |
| no\_NO | Hvor kjent er du med {0} som arbeidsgiver? |
| de\_DE | Wie gut kennen Sie {0} als Arbeitgeber? |
| ja\_JP | 雇用主として{0}のことをどの程度知っていますか? |
| zh\_TW | 作為雇主，您有多熟悉{0}？ |
| pt\_BR | Qual é o seu grau de familiaridade com {0} como empregador? |
| tl\_PH | Gaano ka kapamilyar sa {0} bilang employer? |
| ms\_MY | Sejauh manakah anda mengenali {0} sebagai majikan? |
| cs\_CZ | Jak dobře znáte {0} jako zaměstnavatele? |

### EMPLOYER\_FAMILIARITY Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| VERY\_FAMILIAR | en\_US | True | Very familiar |
|  | es\_ES |  | Mucho |
|  | ro\_RO |  | Foarte familiarizat(ă) |
|  | ru\_RU |  | Довольно осведомлен(а) |
|  | th\_TH |  | คุ้นเคยมาก |
|  | it\_IT |  | Sì, molto bene |
|  | ko\_KR |  | 매우 잘 안다 |
|  | tr\_TR |  | Çok iyi biliyorum |
|  | in\_ID |  | Sangat familiar |
|  | sv\_SE |  | Mycket väl |
|  | nl\_NL |  | Zeer vertrouwd |
|  | pl\_PL |  | Bardzo dobrze |
|  | zh\_CN |  | 非常熟悉 |
|  | da\_DK |  | Godt bekendt |
|  | fr\_FR |  | Très bien |
|  | no\_NO |  | Veldig kjent |
|  | de\_DE |  | Sehr gut |
|  | ja\_JP |  | 非常によく知っている |
|  | zh\_TW |  | 非常熟悉 |
|  | pt\_BR |  | Muito familiar |
|  | tl\_PH |  | Masyadong pamilya |
|  | ms\_MY |  | Amat tahu |
|  | cs\_CZ |  | Velmi dobře |
| SOMEWHAT\_FAMILIAR | en\_US | True | Somewhat familiar |
|  | es\_ES |  | Algo |
|  | ro\_RO |  | Oarecum familiarizat(ă) |
|  | ru\_RU |  | Осведомлен(а) |
|  | th\_TH |  | ค่อนข้างคุ้นเคย |
|  | it\_IT |  | Abbastanza bene |
|  | ko\_KR |  | 어느정도 안다 |
|  | tr\_TR |  | Biraz biliyorum |
|  | in\_ID |  | Agak familiar |
|  | sv\_SE |  | En del |
|  | nl\_NL |  | Redelijk bekend |
|  | pl\_PL |  | Dość dobrze |
|  | zh\_CN |  | 比较熟悉 |
|  | da\_DK |  | Bekendt |
|  | fr\_FR |  | Un peu |
|  | no\_NO |  | Litt kjent |
|  | de\_DE |  | Einigermaßen gut |
|  | ja\_JP |  | ある程度知っている |
|  | zh\_TW |  | 還算熟悉 |
|  | pt\_BR |  | Relativamente familiar |
|  | tl\_PH |  | Medyo pamilyar |
|  | ms\_MY |  | Agak tahu |
|  | cs\_CZ |  | Trochu |
| ONLY\_HEARD\_THE\_NAME | en\_US | False | I've only heard the name |
|  | es\_ES |  | Me suena el nombre |
|  | ro\_RO |  | Am auzit doar de nume |
|  | ru\_RU |  | Я только слышал(а) название |
|  | th\_TH |  | เคยได้ยินแค่ชื่อ |
|  | it\_IT |  | Ne ho sentito parlare |
|  | ko\_KR |  | 이름만 들어봤다 |
|  | tr\_TR |  | Sadece adını duydum |
|  | in\_ID |  | Hanya pernah mendengar namanya |
|  | sv\_SE |  | Jag har bara hört namnet |
|  | nl\_NL |  | Ik heb alleen de naam gehoord. |
|  | pl\_PL |  | Znam tylko nazwę |
|  | zh\_CN |  | 略有耳闻 |
|  | da\_DK |  | Jeg har kun hørt navnet |
|  | fr\_FR |  | Je ne connais que le nom |
|  | no\_NO |  | Jeg har bare hørt navnet |
|  | de\_DE |  | Ich habe nur den Namen gehört |
|  | ja\_JP |  | 名前は聞いたことがある |
|  | zh\_TW |  | 我只聽說過這個名稱 |
|  | pt\_BR |  | Eu só ouvi o nome |
|  | tl\_PH |  | Narinig ko na lang ang pangalan |
|  | ms\_MY |  | Saya hanya pernah mendengar namanya |
|  | cs\_CZ |  | Jen jsem o tom slyšel(a) |
| NOT\_AT\_ALL\_FAMILIAR | en\_US | False | Not at all familiar |
|  | es\_ES |  | Nada |
|  | ro\_RO |  | Nu sunt deloc familiarizat |
|  | ru\_RU |  | Совсем не осведомлен(а) |
|  | th\_TH |  | ไม่คุ้นเลย |
|  | it\_IT |  | No |
|  | ko\_KR |  | 전혀 모르겠다 |
|  | tr\_TR |  | Pek bilmiyorum |
|  | in\_ID |  | Sama sekali tidak familiar |
|  | sv\_SE |  | Känner inte till |
|  | nl\_NL |  | Helemaal niet bekend |
|  | pl\_PL |  | Nie znam w ogóle |
|  | zh\_CN |  | 一点也不熟悉 |
|  | da\_DK |  | Slet ikke bekendt |
|  | fr\_FR |  | Pas du tout |
|  | no\_NO |  | Ikke kjent i det hele tatt |
|  | de\_DE |  | Überhaupt nicht gut |
|  | ja\_JP |  | まったく知らない |
|  | zh\_TW |  | 一點也不熟悉 |
|  | pt\_BR |  | Nem um pouco familiar |
|  | tl\_PH |  | Hindi talaga pamilyar |
|  | ms\_MY |  | Langsung tidak tahu |
|  | cs\_CZ |  | Vůbec |

### EMPLOYER\_FAVORABILITY Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | How favorably do you view {0} as an employer? |
| es\_ES | ¿Cuál es tu opinión sobre {0} como empresa donde trabajar? |
| ro\_RO | Cât de favorabil vedeți pe {0} în calitate de angajator? |
| ru\_RU | Как вы относитесь к компании {0} в качестве работодателя? |
| th\_TH | คุณรู้สึกชื่นชอบ {0} ในฐานะนายจ้างมากน้อยเพียงใด |
| it\_IT | Vedi {0} in modo favorevole come datore di lavoro? |
| ko\_KR | 고용주로서 {0}에 대한 호감도는 어떤가요? |
| tr\_TR | {0} için işveren olarak görüşünüz ne kadar olumlu? |
| in\_ID | Seberapa suka Anda dengan {0} sebagai penyedia kerja? |
| sv\_SE | Hur positivt ser du på {0} som arbetsgivare? |
| nl\_NL | In hoeverre hebt u een voorkeur voor {0} als werkgever? |
| pl\_PL | Jak postrzegasz {0} w roli pracodawcy? |
| zh\_CN | 您对{0}的雇主身份的赞成度如何？ |
| da\_DK | Hvor positivt indstillet er du over for {0} som arbejdsgiver? |
| fr\_FR | Que pensez-vous de {0} en tant qu’employeur ? |
| no\_NO | Hvor gunstig ser du på {0} som arbeidsgiver? |
| de\_DE | Wie positiv sehen Sie {0} als Arbeitgeber? |
| ja\_JP | 雇用主として、{0}に対してどれくらい好感度を持っていますか? |
| zh\_TW | 作為雇主，您有多看好{0}？ |
| pt\_BR | Qual sua opinião sobre {0} como empregador? |
| tl\_PH | Gaano kapaborable ang tingin mo sa {0} bilang employer? |
| ms\_MY | Sejauh manakah anda menyenangi {0} sebagai majikan? |
| cs\_CZ | Jak vnímáte {0} jako zaměstnavatele? |

### EMPLOYER\_FAVORABILITY Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| VERY\_FAVORABLE | en\_US | True | Very favorable |
|  | es\_ES |  | Muy favorable |
|  | ro\_RO |  | Foarte favorabil |
|  | ru\_RU |  | Очень хорошо |
|  | th\_TH |  | ชื่นชอบมาก |
|  | it\_IT |  | Molto favorevole |
|  | ko\_KR |  | 매우 호감 |
|  | tr\_TR |  | Çok olumlu |
|  | in\_ID |  | Sangat suka |
|  | sv\_SE |  | Mycket positivt |
|  | nl\_NL |  | Zeer gunstig |
|  | pl\_PL |  | Bardzo korzystne |
|  | zh\_CN |  | 非常喜欢 |
|  | da\_DK |  | Meget positiv |
|  | fr\_FR |  | J’aime beaucoup |
|  | no\_NO |  | Svært gunstig |
|  | de\_DE |  | Sehr günstig |
|  | ja\_JP |  | 非常に好き |
|  | zh\_TW |  | 非常看好 |
|  | pt\_BR |  | Muito favorável |
|  | tl\_PH |  | Masyadong pabor |
|  | ms\_MY |  | Amat baik |
|  | cs\_CZ |  | Velmi pozitivně |
| SOMEWHAT\_FAVORABLE | en\_US | True | Somewhat favorable |
|  | es\_ES |  | Algo favorable |
|  | ro\_RO |  | Oarecum favorabil |
|  | ru\_RU |  | Хорошо |
|  | th\_TH |  | ค่อนข้างชอบ |
|  | it\_IT |  | Abbastanza favorevole |
|  | ko\_KR |  | 어느정도 호감 |
|  | tr\_TR |  | Biraz olumlu |
|  | in\_ID |  | Agak suka |
|  | sv\_SE |  | Lite positivt |
|  | nl\_NL |  | Enigszins gunstig |
|  | pl\_PL |  | Dość korzystnie |
|  | zh\_CN |  | 比较喜欢 |
|  | da\_DK |  | Positiv |
|  | fr\_FR |  | J’aime un peu |
|  | no\_NO |  | Noe gunstig |
|  | de\_DE |  | Etwas günstig |
|  | ja\_JP |  | どちらかと言えば好き |
|  | zh\_TW |  | 有點看好 |
|  | pt\_BR |  | Relativamente favorável |
|  | tl\_PH |  | Medyo pabor |
|  | ms\_MY |  | Agak baik |
|  | cs\_CZ |  | Spíše pozitivně |
| NEUTRAL | en\_US | False | Neutral |
|  | es\_ES |  | Neutro |
|  | ro\_RO |  | Neutru |
|  | ru\_RU |  | Нейтрально |
|  | th\_TH |  | เป็นกลาง |
|  | it\_IT |  | Neutrale |
|  | ko\_KR |  | 중립 |
|  | tr\_TR |  | Nötr |
|  | in\_ID |  | Biasa saja |
|  | sv\_SE |  | Neutral |
|  | nl\_NL |  | Neutraal |
|  | pl\_PL |  | Neutralnie |
|  | zh\_CN |  | 中立 |
|  | da\_DK |  | Neutral |
|  | fr\_FR |  | Neutre |
|  | no\_NO |  | Nøytral |
|  | de\_DE |  | Neutral |
|  | ja\_JP |  | 普通 |
|  | zh\_TW |  | 還好 |
|  | pt\_BR |  | Neutra |
|  | tl\_PH |  | Katamtaman |
|  | ms\_MY |  | Neutral |
|  | cs\_CZ |  | Neutrálně |
| SOMEWHAT\_UNFAVORABLE | en\_US | False | Somewhat unfavorable |
|  | es\_ES |  | Algo desfavorable |
|  | ro\_RO |  | Oarecum nefavorabil |
|  | ru\_RU |  | Отрицательно |
|  | th\_TH |  | ค่อนข้างไม่ชอบ |
|  | it\_IT |  | Abbastanza sfavorevole |
|  | ko\_KR |  | 다소 비호감 |
|  | tr\_TR |  | Biraz olumsuz |
|  | in\_ID |  | Agak tidak suka |
|  | sv\_SE |  | Lite negativt |
|  | nl\_NL |  | Enigszins ongunstig |
|  | pl\_PL |  | Dość niekorzystnie |
|  | zh\_CN |  | 不太喜欢 |
|  | da\_DK |  | Negativ |
|  | fr\_FR |  | Je n’aime pas trop |
|  | no\_NO |  | Litt ugunstig |
|  | de\_DE |  | Etwas ungünstig |
|  | ja\_JP |  | どちらかと言えば嫌い |
|  | zh\_TW |  | 有點不看好 |
|  | pt\_BR |  | Relativamente desfavorável |
|  | tl\_PH |  | Medyo hindi pabor |
|  | ms\_MY |  | Agak tidak baik |
|  | cs\_CZ |  | Spíše negativně |
| VERY\_UNFAVORABLE | en\_US | False | Very unfavorable |
|  | es\_ES |  | Muy desfavorable |
|  | ro\_RO |  | Foarte nefavorabil |
|  | ru\_RU |  | Очень отрицательно |
|  | th\_TH |  | ไม่ชอบเลย |
|  | it\_IT |  | Molto sfavorevole |
|  | ko\_KR |  | 매우 비호감 |
|  | tr\_TR |  | Çok olumsuz |
|  | in\_ID |  | Sangat tidak suka |
|  | sv\_SE |  | Mycket negativt |
|  | nl\_NL |  | Zeer ongunstig |
|  | pl\_PL |  | Bardzo niekorzystne |
|  | zh\_CN |  | 非常不喜欢 |
|  | da\_DK |  | Meget negativ |
|  | fr\_FR |  | Je n’aime pas du tout |
|  | no\_NO |  | Veldig ugunstig |
|  | de\_DE |  | Sehr ungünstig |
|  | ja\_JP |  | 非常に嫌い |
|  | zh\_TW |  | 非常不看好 |
|  | pt\_BR |  | Muito desfavorável |
|  | tl\_PH |  | Masyadong hindi pabor |
|  | ms\_MY |  | Amat tidak baik |
|  | cs\_CZ |  | Velmi negativně |

### EMPLOYER\_RECOMMENDATION Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | How likely would you recommend {0} as an employer to your friend or colleague? |
| es\_ES | ¿Qué probabilidad hay de que recomiendes {0} como empresa donde trabajar a otras personas? |
| ro\_RO | Cât este de probabil să recomandați pe {0}, în calitate de angajator, prietenului sau colegului dvs.? |
| ru\_RU | С какой вероятностью вы бы порекомендовали компанию {0} в качестве работодателя своему другу или коллеге? |
| th\_TH | คุณมีแนวโน้มที่จะแนะนำ {0} เป็นนายจ้างให้เพื่อนหรือเพื่อนร่วมงานของคุณมากน้อยเพียงใด |
| it\_IT | Quanto è probabile che tu raccomandi {0} come datore di lavoro ad amici o colleghi? |
| ko\_KR | 고용주로서 친구나 동료에게 {0}을(를) 추천하시겠어요? |
| tr\_TR | {0} şirketini işveren olarak arkadaşlarınıza ne kadar önerirsiniz? |
| in\_ID | Seberapa besar kemungkinan Anda merekomendasikan {0} sebagai penyedia kerja kepada teman atau kolega Anda? |
| sv\_SE | Hur sannolikt är det att du skulle rekommendera {0} som arbetsgivare till en vän eller kollega? |
| nl\_NL | Hoe waarschijnlijk is het dat u {0} zou aanbevelen als werkgever aan een vriend of collega? |
| pl\_PL | Jak prawdopodobne jest, że polecisz {0} jako pracodawcę swojemu znajomemu lub współpracownikowi? |
| zh\_CN | 您将{0}作为雇主推荐给朋友或同事的可能性有多大？ |
| da\_DK | Hvor sandsynligt er det, at du vil anbefale {0} til din ven eller kollega som arbejdsgiver? |
| fr\_FR | Recommanderiez-vous {0} en tant qu’employeur à vos amis ou collègues ? |
| no\_NO | Hvor sannsynlig er det at du vil anbefale {0} som arbeidsgiver til en venn eller kollega? |
| de\_DE | Wie wahrscheinlich ist es, dass Sie {0} im Freundes- und Kollegenkreis als Arbeitgeber empfehlen würden? |
| ja\_JP | 雇用主として、友人や同僚に{0}を推薦する可能性はどのくらいありますか? |
| zh\_TW | 您向朋友或同事推薦{0}作為雇主的可能性有多大？ |
| pt\_BR | Qual é a probabilidade de você recomendar {0} como empregador a um amigo ou colega? |
| tl\_PH | Gaano kamalamang na irerekomenda mo ang {0} bilang employer sa iyong kaibigan o kasamahan? |
| ms\_MY | Apakah kemungkinan anda akan mengesyorkan {0} sebagai majikan kepada rakan atau rakan sekerja anda? |
| cs\_CZ | Jak pravděpodobné je, že byste doporučil(a) {0} jako zaměstnavatele svému příteli nebo kolegovi? |

### EMPLOYER\_RECOMMENDATION Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| VERY\_LIKELY | en\_US | True | Very likely |
|  | es\_ES |  | Muy probable |
|  | ro\_RO |  | Foarte probabil |
|  | ru\_RU |  | Весьма вероятно |
|  | th\_TH |  | มีแนวโน้มมาก |
|  | it\_IT |  | Molto probabile |
|  | ko\_KR |  | 가능성 매우 큼 |
|  | tr\_TR |  | Büyük olasılıkla |
|  | in\_ID |  | Sangat mungkin |
|  | sv\_SE |  | Mycket sannolikt |
|  | nl\_NL |  | Zeer waarschijnlijk |
|  | pl\_PL |  | Bardzo prawdopodobne |
|  | zh\_CN |  | 很有可能 |
|  | da\_DK |  | Meget sandsynligt |
|  | fr\_FR |  | Très probable |
|  | no\_NO |  | Svært sannsynlig |
|  | de\_DE |  | Sehr wahrscheinlich |
|  | ja\_JP |  | 可能性は非常に高い |
|  | zh\_TW |  | 很有可能 |
|  | pt\_BR |  | Muito provável |
|  | tl\_PH |  | Talagang malamang |
|  | ms\_MY |  | Amat mungkin |
|  | cs\_CZ |  | Určitě ano |
| SOMEWHAT\_LIKELY | en\_US | True | Somewhat likely |
|  | es\_ES |  | Algo probable |
|  | ro\_RO |  | Oarecum probabil |
|  | ru\_RU |  | Вполне вероятно |
|  | th\_TH |  | ค่อนข้างมีแนวโน้ม |
|  | it\_IT |  | Abbastanza probabile |
|  | ko\_KR |  | 가능성 높음 |
|  | tr\_TR |  | Belki |
|  | in\_ID |  | Agak mungkin |
|  | sv\_SE |  | Ganska sannolikt |
|  | nl\_NL |  | Enigszins waarschijnlijk |
|  | pl\_PL |  | Dość prawdopodobne |
|  | zh\_CN |  | 有可能 |
|  | da\_DK |  | Sandsynligt |
|  | fr\_FR |  | Assez probable |
|  | no\_NO |  | Noe sannsynlig |
|  | de\_DE |  | Eher wahrscheinlich |
|  | ja\_JP |  | どちらかと言えば可能性は高い |
|  | zh\_TW |  | 有點可能 |
|  | pt\_BR |  | Relativamente provável |
|  | tl\_PH |  | Medyo malamang |
|  | ms\_MY |  | Agak mungkin |
|  | cs\_CZ |  | Spíše ano |
| NEUTRAL | en\_US | False | Neutral |
|  | es\_ES |  | Neutro |
|  | ro\_RO |  | Neutru |
|  | ru\_RU |  | Нейтрально |
|  | th\_TH |  | เป็นกลาง |
|  | it\_IT |  | Neutrale |
|  | ko\_KR |  | 중립 |
|  | tr\_TR |  | Nötr |
|  | in\_ID |  | Biasa saja |
|  | sv\_SE |  | Neutral |
|  | nl\_NL |  | Neutraal |
|  | pl\_PL |  | Neutralnie |
|  | zh\_CN |  | 中立 |
|  | da\_DK |  | Neutral |
|  | fr\_FR |  | Neutre |
|  | no\_NO |  | Nøytral |
|  | de\_DE |  | Neutral |
|  | ja\_JP |  | 普通 |
|  | zh\_TW |  | 還好 |
|  | pt\_BR |  | Neutra |
|  | tl\_PH |  | Katamtaman |
|  | ms\_MY |  | Neutral |
|  | cs\_CZ |  | Neutrálně |
| SOMEWHAT\_UNLIKELY | en\_US | False | Somewhat unlikely |
|  | es\_ES |  | Bastante improbable |
|  | ro\_RO |  | Oarecum improbabil |
|  | ru\_RU |  | Маловероятно |
|  | th\_TH |  | มีแนวโน้มค่อนข้างน้อย |
|  | it\_IT |  | Abbastanza improbabile |
|  | ko\_KR |  | 가능성 있음 |
|  | tr\_TR |  | Sanmıyorum |
|  | in\_ID |  | Agak tidak mungkin |
|  | sv\_SE |  | Ganska osannolikt |
|  | nl\_NL |  | Enigszins onwaarschijnlijk |
|  | pl\_PL |  | Mało prawdopodobne |
|  | zh\_CN |  | 不太可能 |
|  | da\_DK |  | Usandsynligt |
|  | fr\_FR |  | Assez improbable |
|  | no\_NO |  | Noe usannsynlig |
|  | de\_DE |  | Eher unwahrscheinlich |
|  | ja\_JP |  | どちらかと言えば可能性は低い |
|  | zh\_TW |  | 有點不可能 |
|  | pt\_BR |  | Relativamente improvável |
|  | tl\_PH |  | Medyo hindi malamang |
|  | ms\_MY |  | Agak tidak mungkin |
|  | cs\_CZ |  | Spíše ne |
| VERY\_UNLIKELY | en\_US | False | Very unlikely |
|  | es\_ES |  | Muy improbable |
|  | ro\_RO |  | Foarte improbabil |
|  | ru\_RU |  | Очень маловероятно |
|  | th\_TH |  | ไม่มีแนวโน้มเลย |
|  | it\_IT |  | Molto improbabile |
|  | ko\_KR |  | 가능성 매우 낮음 |
|  | tr\_TR |  | Çok düşük bir ihtimal |
|  | in\_ID |  | Sangat tidak mungkin |
|  | sv\_SE |  | Mycket osannolikt |
|  | nl\_NL |  | Zeer onwaarschijnlijk |
|  | pl\_PL |  | Nieprawdopodobne |
|  | zh\_CN |  | 完全不可能 |
|  | da\_DK |  | Meget usandsynligt |
|  | fr\_FR |  | Très peu probable |
|  | no\_NO |  | Svært usannsynlig |
|  | de\_DE |  | Sehr unwahrscheinlich |
|  | ja\_JP |  | 可能性は非常に低い |
|  | zh\_TW |  | 不太可能 |
|  | pt\_BR |  | Muito improvável |
|  | tl\_PH |  | Napaka malamang na hindi |
|  | ms\_MY |  | Amat tidak mungkin |
|  | cs\_CZ |  | Určitě ne |

### EMPLOYER\_CONSIDERATION Question Text

| Locale | Localized Question Text |
| --- | --- |
| en\_US | If you were looking for a job, how likely would you be to consider {0}? |
| es\_ES | Si buscas empleo, ¿qué probabilidad hay de que te plantees trabajar en {0}? |
| ro\_RO | Dacă ați fi în căutarea unui job, cât de probabil ați fi să luați în considerare pe {0}? |
| ru\_RU | Если бы вы искали работу, с какой вероятностью вы бы рассмотрели компанию {0}? |
| th\_TH | หากคุณกำลังมองหางาน คุณจะพิจารณา {0} มากน้อยเพียงใด |
| it\_IT | Se stessi cercando lavoro, con quale probabilità prenderesti in considerazione {0}? |
| ko\_KR | 구직 중이시면 {0}을(를) 고려해 보시겠어요? |
| tr\_TR | İş arıyorsanız, {0} şirketini ne kadar düşünürsünüz? |
| in\_ID | Jika Anda mencari pekerjaan, seberapa besar kemungkinan Anda mempertimbangkannya {0}? |
| sv\_SE | Om du skulle leta efter ett jobb, hur sannolikt är det att du skulle överväga {0}? |
| nl\_NL | Als u op zoek zou zijn naar een baan, hoe waarschijnlijk is het dan dat u {0} in overweging zou nemen? |
| pl\_PL | Jeśli będziesz szukać pracy, jak prawdopodobne jest, że weźmiesz pod uwagę {0}? |
| zh\_CN | 如果您正在求职，您考虑{0}的可能性有多大？ |
| da\_DK | Hvor sandsynligt er det, at du vil overveje {0}, hvis du er på udkig efter et nyt job? |
| fr\_FR | Si vous étiez à la recherche d’un emploi, seriez-vous susceptible de considérer une offre d’emploi de {0} ? |
| no\_NO | Hvis du var på utkikk etter en jobb, hvor sannsynlig er det at du vil vurdere {0}? |
| de\_DE | Angenommen, Sie wären auf Jobsuche. Wie wahrscheinlich ist es, dass Sie {0} als Arbeitgeber in Betracht ziehen würden? |
| ja\_JP | 仕事を探しているときに、{0}を検討する可能性はどのくらいありますか? |
| zh\_TW | 如果您正在求職，考慮{0}的可能性有多大？ |
| pt\_BR | Se você estivesse procurando emprego, qual seria a probabilidade de você considerar {0}? |
| tl\_PH | Kung naghahanap ka ng trabaho, gaano kamalamang na isasaalang-alang mo ang {0}? |
| ms\_MY | Jika anda mencari pekerjaan, apakah kemungkinan anda untuk mempertimbangkan {0}? |
| cs\_CZ | Pokud byste hledal(a) práci, jak pravděpodobné je, že zvážíte {0}? |

### EMPLOYER\_CONSIDERATION Answers

| AdLiftSurveyAnswer | Locale | Is Desired | Localized Answer Text |
| --- | --- | --- | --- |
| VERY\_LIKELY | en\_US | True | Very likely |
|  | es\_ES |  | Muy probable |
|  | ro\_RO |  | Foarte probabil |
|  | ru\_RU |  | Весьма вероятно |
|  | th\_TH |  | มีแนวโน้มมาก |
|  | it\_IT |  | Molto probabile |
|  | ko\_KR |  | 가능성 매우 큼 |
|  | tr\_TR |  | Büyük olasılıkla |
|  | in\_ID |  | Sangat mungkin |
|  | sv\_SE |  | Mycket sannolikt |
|  | nl\_NL |  | Zeer waarschijnlijk |
|  | pl\_PL |  | Bardzo prawdopodobne |
|  | zh\_CN |  | 很有可能 |
|  | da\_DK |  | Meget sandsynligt |
|  | fr\_FR |  | Très probable |
|  | no\_NO |  | Svært sannsynlig |
|  | de\_DE |  | Sehr wahrscheinlich |
|  | ja\_JP |  | 可能性は非常に高い |
|  | zh\_TW |  | 很有可能 |
|  | pt\_BR |  | Muito provável |
|  | tl\_PH |  | Talagang malamang |
|  | ms\_MY |  | Amat mungkin |
|  | cs\_CZ |  | Určitě ano |
| SOMEWHAT\_LIKELY | en\_US | True | Somewhat likely |
|  | es\_ES |  | Algo probable |
|  | ro\_RO |  | Oarecum probabil |
|  | ru\_RU |  | Вполне вероятно |
|  | th\_TH |  | ค่อนข้างมีแนวโน้ม |
|  | it\_IT |  | Abbastanza probabile |
|  | ko\_KR |  | 가능성 높음 |
|  | tr\_TR |  | Belki |
|  | in\_ID |  | Agak mungkin |
|  | sv\_SE |  | Ganska sannolikt |
|  | nl\_NL |  | Enigszins waarschijnlijk |
|  | pl\_PL |  | Dość prawdopodobne |
|  | zh\_CN |  | 有可能 |
|  | da\_DK |  | Sandsynligt |
|  | fr\_FR |  | Assez probable |
|  | no\_NO |  | Noe sannsynlig |
|  | de\_DE |  | Eher wahrscheinlich |
|  | ja\_JP |  | どちらかと言えば可能性は高い |
|  | zh\_TW |  | 有點可能 |
|  | pt\_BR |  | Relativamente provável |
|  | tl\_PH |  | Medyo malamang |
|  | ms\_MY |  | Agak mungkin |
|  | cs\_CZ |  | Spíše ano |
| NEUTRAL | en\_US | False | Neutral |
|  | es\_ES |  | Neutro |
|  | ro\_RO |  | Neutru |
|  | ru\_RU |  | Нейтрально |
|  | th\_TH |  | เป็นกลาง |
|  | it\_IT |  | Neutrale |
|  | ko\_KR |  | 중립 |
|  | tr\_TR |  | Nötr |
|  | in\_ID |  | Biasa saja |
|  | sv\_SE |  | Neutral |
|  | nl\_NL |  | Neutraal |
|  | pl\_PL |  | Neutralnie |
|  | zh\_CN |  | 中立 |
|  | da\_DK |  | Neutral |
|  | fr\_FR |  | Neutre |
|  | no\_NO |  | Nøytral |
|  | de\_DE |  | Neutral |
|  | ja\_JP |  | 普通 |
|  | zh\_TW |  | 還好 |
|  | pt\_BR |  | Neutra |
|  | tl\_PH |  | Katamtaman |
|  | ms\_MY |  | Neutral |
|  | cs\_CZ |  | Neutrálně |
| SOMEWHAT\_UNLIKELY | en\_US | False | Somewhat unlikely |
|  | es\_ES |  | Bastante improbable |
|  | ro\_RO |  | Oarecum improbabil |
|  | ru\_RU |  | Маловероятно |
|  | th\_TH |  | มีแนวโน้มค่อนข้างน้อย |
|  | it\_IT |  | Abbastanza improbabile |
|  | ko\_KR |  | 가능성 있음 |
|  | tr\_TR |  | Sanmıyorum |
|  | in\_ID |  | Agak tidak mungkin |
|  | sv\_SE |  | Ganska osannolikt |
|  | nl\_NL |  | Enigszins onwaarschijnlijk |
|  | pl\_PL |  | Mało prawdopodobne |
|  | zh\_CN |  | 不太可能 |
|  | da\_DK |  | Usandsynligt |
|  | fr\_FR |  | Assez improbable |
|  | no\_NO |  | Noe usannsynlig |
|  | de\_DE |  | Eher unwahrscheinlich |
|  | ja\_JP |  | どちらかと言えば可能性は低い |
|  | zh\_TW |  | 有點不可能 |
|  | pt\_BR |  | Relativamente improvável |
|  | tl\_PH |  | Medyo hindi malamang |
|  | ms\_MY |  | Agak tidak mungkin |
|  | cs\_CZ |  | Spíše ne |
| VERY\_UNLIKELY | en\_US | False | Very unlikely |
|  | es\_ES |  | Muy improbable |
|  | ro\_RO |  | Foarte improbabil |
|  | ru\_RU |  | Очень маловероятно |
|  | th\_TH |  | ไม่มีแนวโน้มเลย |
|  | it\_IT |  | Molto improbabile |
|  | ko\_KR |  | 가능성 매우 낮음 |
|  | tr\_TR |  | Çok düşük bir ihtimal |
|  | in\_ID |  | Sangat tidak mungkin |
|  | sv\_SE |  | Mycket osannolikt |
|  | nl\_NL |  | Zeer onwaarschijnlijk |
|  | pl\_PL |  | Nieprawdopodobne |
|  | zh\_CN |  | 完全不可能 |
|  | da\_DK |  | Meget usandsynligt |
|  | fr\_FR |  | Très peu probable |
|  | no\_NO |  | Svært usannsynlig |
|  | de\_DE |  | Sehr unwahrscheinlich |
|  | ja\_JP |  | 可能性は非常に低い |
|  | zh\_TW |  | 不太可能 |
|  | pt\_BR |  | Muito improvável |
|  | tl\_PH |  | Napaka malamang na hindi |
|  | ms\_MY |  | Amat tidak mungkin |
|  | cs\_CZ |  | Určitě ne |