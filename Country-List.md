
# Country List

## What this is and where it is used

`Country` is a required field when you create or update a user ([Create New User](Create-New-User), [Upsert User](Upsert-(Create-or-Update)-User), [Manage User](Manage-User)). This page lists the values that are accepted. Members' countries are also returned as `CountryName` by [Lookup users who joined since a date](Lookup-User#lookup-users-who-joined-since-a-date). See [Version 2 endpoints](Version-2) for the other pages.

## How the value is matched

The `Country` field accepts the Name, Code (two-letter) or Iso Code (three-letter) of any country in the list below (case insensitive).

* The value you send is compared with the **Name**, the **Code** and the **Iso Code** columns. The first country where any one of them matches is used.
* Matching is not case sensitive (`gbr`, `GBR` and `Gbr` are the same), but otherwise it must be an exact match. Spaces, accents and punctuation must be exactly as in the table, and leading or trailing spaces are not removed.
* The one special case is the exact value `US`, which is treated as `USA`.
* A few countries (for example Iran, Tanzania, Venezuela) have an extra row in the table where the Code is the country's short name and there is no Iso Code. Those short names are accepted as well as the official ones. If you are unsure, use the three-letter Iso Code, which is the least ambiguous.
* The United Kingdom is listed as `UK` (code `UK`, Iso Code `GBR`). The code `GB` is **not** in the list.
* The `Country` value is required: an empty value returns `400` with `Country is required`, and a value that matches nothing returns `400` with `Invalid Country`. On an update to an existing user, a value that matches nothing leaves the user's country unchanged.
* The set of countries is held by EZ Loyalty as configuration, not fixed in the API itself, so it can be extended. If a country you need is rejected with `Invalid Country`, contact EZ Loyalty support.
* Countries are stored and returned by their **Name** from the table (for example a member created with `GBR` has the country name `UK`).

### Examples

| You send | Result |
|---|---|
| `GBR` | United Kingdom (`UK`) |
| `uk` | United Kingdom (`UK`) |
| `US` or `USA` or `usa` | United States (`USA`) |
| `Germany`, `DE` or `DEU` | Germany |
| `GB` | `400` - `Invalid Country` |
| `` (empty) | `400` - `Country is required` |

### Error example

```json
{
    "ResultDetails": "Invalid Country",
    "Result": "400- NOT OK"
}
```

## The list

Name | Code | Iso Code
-- | -- | --
UK | UK | GBR
USA | US | USA
Afghanistan | AF | AFG
Åland Islands | AX | ALA
Albania | AL | ALB
Algeria | DZ | DZA
American Samoa | AS | ASM
Andorra | AD | AND
Angola | AO | AGO
Anguilla | AI | AIA
Antarctica | AQ | ATA
Antigua and Barbuda | AG | ATG
Argentina | AR | ARG
Armenia | AM | ARM
Aruba | AW | ABW
Australia | AU | AUS
Austria | AT | AUT
Azerbaijan | AZ | AZE
Bahamas (the) | BS | BHS
Bahrain | BH | BHR
Bangladesh | BD | BGD
Barbados | BB | BRB
Belarus | BY | BLR
Belgium | BE | BEL
Belize | BZ | BLZ
Benin | BJ | BEN
Bermuda | BM | BMU
Bhutan | BT | BTN
Bolivia | BO | BOL
Bonaire, Sint Eustatius and Saba | BQ | BES
Bosnia and Herzegovina | BA | BIH
Botswana | BW | BWA
Bouvet Island | BV | BVT
Brazil | BR | BRA
British Indian Ocean Territory (the) | IO | IOT
Brunei Darussalam | BN | BRN
Bulgaria | BG | BGR
Burkina Faso | BF | BFA
Burundi | BI | BDI
Cabo Verde | CV | CPV
Cambodia | KH | KHM
Cameroon | CM | CMR
Canada | CA | CAN
Cayman Islands | KY | CYM
Central African Republic (the) | CF | CAF
Chad | TD | TCD
Chile | CL | CHL
China | CN | CHN
Christmas Island | CX | CXR
Cocos (Keeling) Islands (the) | CC | CCK
Colombia | CO | COL
Comoros (the) | KM | COM
Congo (the) | CG | COG
Congo (the Democratic Republic of the) | CD | COD
Cook Islands (the) | CK | COK
Costa Rica | CR | CRI
Côte d'Ivoire | CI | CIV
Croatia | HR | HRV
Cuba | CU | CUB
Curaçao | CW | CUW
Cyprus | CY | CYP
Czechia | CZ | CZE
Denmark | DK | DNK
Djibouti | DJ | DJI
Dominica | DM | DMA
Dominican Republic | DO | DOM
Ecuador | EC | ECU
Egypt | EG | EGY
El Salvador | SV | SLV
Equatorial Guinea | GQ | GNQ
Eritrea | ER | ERI
Estonia | EE | EST
Eswatini | SZ | SWZ
Ethiopia | ET | ETH
Falkland Islands (the) [Malvinas] | FK | FLK
Faroe Islands (the) | FO | FRO
Fiji | FJ | FJI
Finland | FI | FIN
France | FR | FRA
French Guiana | GF | GUF
French Polynesia | PF | PYF
French Southern Territories (the) | TF | ATF
Gabon | GA | GAB
Galápagos | Galápagos |  
Gambia (the) | GM | GMB
Georgia | GE | GEO
Germany | DE | DEU
Ghana | GH | GHA
Gibraltar | GI | GIB
Greece | GR | GRC
Greenland | GL | GRL
Grenada | GD | GRD
Guadeloupe | GP | GLP
Guam | GU | GUM
Guatemala | GT | GTM
Guernsey | GG | GGY
Guinea | GN | GIN
Guinea-Bissau | GW | GNB
Guyana | GY | GUY
Haiti | HT | HTI
Heard Island and McDonald Islands | HM | HMD
Holy See (the) | VA | VAT
Honduras | HN | HND
Hong Kong | HK | HKG
Hungary | HU | HUN
Iceland | IS | ISL
India | IN | IND
Indonesia | ID | IDN
Iran | Iran |  
Iran (Islamic Republic of) | IR | IRN
Iraq | IQ | IRQ
Ireland | IE | IRL
Isle of Man | IM | IMN
Israel | IL | ISR
Italy | IT | ITA
Jamaica | JM | JAM
Japan | JP | JPN
Jersey | JE | JEY
Jordan | JO | JOR
Kazakhstan | KZ | KAZ
Kenya | KE | KEN
Kiribati | KI | KIR
Korea (the Democratic People's Republic   of) | KP | PRK
Korea (the Republic of) | KR | KOR
Kuwait | KW | KWT
Kyrgyzstan | KG | KGZ
Lao People's Democratic Republic (the) | LA | LAO
Latvia | LV | LVA
Lebanon | LB | LBN
Lesotho | LS | LSO
Liberia | LR | LBR
Libya | LY | LBY
Liechtenstein | LI | LIE
Lithuania | LT | LTU
Luxembourg | LU | LUX
Macao | MO | MAC
Madagascar | MG | MDG
Malawi | MW | MWI
Malaysia | MY | MYS
Maldives | MV | MDV
Mali | ML | MLI
Malta | MT | MLT
Marshall Islands (the) | MH | MHL
Martinique | MQ | MTQ
Mauritania | MR | MRT
Mauritius | MU | MUS
Mayotte | YT | MYT
Mexico | MX | MEX
Micronesia (Federated States of) | FM | FSM
Moldova (the Republic of) | MD | MDA
Monaco | MC | MCO
Mongolia | MN | MNG
Montenegro | ME | MNE
Montserrat | MS | MSR
Morocco | MA | MAR
Mozambique | MZ | MOZ
Myanmar | MM | MMR
Namibia | NA | NAM
Nauru | NR | NRU
Nepal | NP | NPL
Netherlands | NL | NLD
New Caledonia | NC | NCL
New Zealand | NZ | NZL
Nicaragua | NI | NIC
Nigeria | NG | NGA
Niger (the) | NE | NER
Niue | NU | NIU
Norfolk Island | NF | NFK
Northern Mariana Islands (the) | MP | MNP
Norway | NO | NOR
Oman | OM | OMN
Pakistan | PK | PAK
Palau | PW | PLW
Palestine, State of | PS | PSE
Panama | PA | PAN
Papua New Guinea | PG | PNG
Paraguay | PY | PRY
Peru | PE | PER
Philippines | PH | PHL
Pitcairn | PN | PCN
Poland | PL | POL
Portugal | PT | PRT
Puerto Rico | PR | PRI
Qatar | QA | QAT
Republic of North Macedonia | MK | MKD
Réunion | RE | REU
Romania | RO | ROU
Russia | RU | RUS
Rwanda | RW | RWA
Saint Barthélemy | BL | BLM
Saint Helena, Ascension and Tristan da   Cunha | SH | SHN
Saint Kitts and Nevis | KN | KNA
Saint Lucia | LC | LCA
Saint Martin (French part) | MF | MAF
Saint Pierre and Miquelon | PM | SPM
Saint Vincent and the Grenadines | VC | VCT
Samoa | WS | WSM
San Marino | SM | SMR
Sao Tome and Principe | ST | STP
Saudi Arabia | Saudi Arabia |  
Senegal | SN | SEN
Serbia | RS | SRB
Seychelles | SC | SYC
Sierra Leone | SL | SLE
Singapore | SG | SGP
Sint Maarten (Dutch part) | SX | SXM
Slovakia | SK | SVK
Slovenia | SI | SVN
Solomon Islands | SB | SLB
Somalia | SO | SOM
South Africa | ZA | ZAF
South America | SA | SAU
South Georgia and the South Sandwich   Islands | GS | SGS
South Sudan | SS | SSD
Spain | ES | ESP
Sri Lanka | LK | LKA
Sudan (the) | SD | SDN
Suriname | SR | SUR
Svalbard and Jan Mayen | SJ | SJM
Sweden | SE | SWE
Switzerland | CH | CHE
Syrian Arab Republic | SY | SYR
Taiwan | TW | TWN
Tajikistan | TJ | TJK
Tanzania | Tanzania |  
Tanzania, United Republic of | TZ | TZA
Thailand | TH | THA
Timor-Leste | TL | TLS
Togo | TG | TGO
Tokelau | TK | TKL
Tonga | TO | TON
Trinidad and Tobago | TT | TTO
Tunisia | TN | TUN
Turkey | TR | TUR
Turkmenistan | TM | TKM
Turks and Caicos Islands (the) | TC | TCA
Tuvalu | TV | TUV
UAE | AE | ARE
Uganda | UG | UGA
Ukraine | UA | UKR
United States Minor Outlying Islands   (the) | UM | UMI
Uruguay | UY | URY
Uzbekistan | UZ | UZB
Vanuatu | VU | VUT
Venezuela | Venezuela |  
Venezuela (Bolivarian Republic of) | VE | VEN
Vietnam | VN | VNM
Virgin Islands (British) | VG | VGB
Virgin Islands (U.S.) | VI | VIR
Wallis and Futuna | WF | WLF
Western Sahara | EH | ESH
Yemen | YE | YEM
Zambia | ZM | ZMB
Zimbabwe | ZW | ZWE


