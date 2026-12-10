# Business Central Actions & Field Reference

Environment-specific API pages (custom `Ocpf` pages). Rediscover with
`bc_actions_search` (keyword `customer`) if names change.

## Actions

| Purpose | Action | Notes |
|---|---|---|
| List / search customers | `List_OcpfCustomers_PAG90842` | OData `filter`, `select`, `top` (default 10), `skip` |
| Create customer | `Create_OcpfCustomer_PAG90842` | Returns `systemId`, `no`, `@odata.etag` |
| Update customer (contact) | `Modify_OcpfCustomer_PAG90842` | **Required:** `If-Match` (etag) + `systemId` |
| Check salesperson | `List_OcpfSalespeople_PAG90858` | `filter: code eq 'JO'` |
| Read BC contacts (optional) | `List_OcpfContacts_PAG90844` | Read-only; no Create Contact action exists |

## Source → Business Central field mapping

| Source column | BC field | Max length |
|---|---|---|
| Company Name | `name` | 100 |
| Address 1 | `address` | 100 |
| Address 2 | `address2` | 50 |
| City | `city` | 30 |
| State / Province | `county` | 30 |
| ZIP / Postal Code | `postCode` | 20 |
| Country | `countryRegionCode` (ISO alpha-2) | 10 |
| Phone | `phoneNo` | 30 |
| *(rule)* | `salespersonCode` = `JO` | 20 |
| *(rule)* | `creditLimitLcy` = 50000 (US) / 100000 (non-US) | decimal |
| Contact Name — **Step 7 only** | `contact` | 100 |
| Contact Email — **Step 7 only** | `eMail` | 80 |

## OData filter tips
- Case-insensitive contains: `contains(tolower(name),'northwind')`
- `or` only works on the **same field**; use `and` across fields → run separate calls
  for name / address / post code checks.
- No `not`; use `ne` for inequality.
- Paginate with `top: 50, skip: 50 …` until all records are read.

## Example calls

**Duplicate check – name**
```json
{"filter": "contains(tolower(name),'northwind') or contains(tolower(name),'lakeside')", "select": "no,name,address,city,postCode,countryRegionCode"}
```

**Create**
```json
{"name": "Northwind Outfitters", "address": "1200 Market Street", "address2": "Suite 400",
 "city": "Philadelphia", "county": "PA", "postCode": "19107", "countryRegionCode": "US",
 "salespersonCode": "JO", "creditLimitLcy": 50000,
 "select": "systemId,no,name,countryRegionCode,salespersonCode,creditLimitLcy"}
```

**Add contact (after create)**
```json
{"If-Match": "W/\"<etag from create response>\"", "systemId": "<systemId>",
 "contact": "Emily Carter", "eMail": "emily.carter@northwindoutfitters.com",
 "select": "no,name,contact,eMail"}
```

**Final verification**
```json
{"filter": "no ge 'C00720' and no le 'C00760'",
 "select": "no,name,city,countryRegionCode,salespersonCode,creditLimitLcy,contact,eMail,primaryContactNo"}
```

## Common ISO alpha-2 codes
US United States · GB United Kingdom (not UK) · CA Canada · MX Mexico · DE Germany ·
FR France · IT Italy · ES Spain · NL Netherlands · BE Belgium · PL Poland · DK Denmark ·
SE Sweden · NO Norway · IE Ireland · CH Switzerland · AT Austria · TR Türkiye ·
AU Australia · NZ New Zealand · IN India · JP Japan · CN China · SG Singapore ·
TH Thailand · AE United Arab Emirates · SA Saudi Arabia · BR Brazil · ZA South Africa

## Ambiguous cities (ask unless state/ZIP/other clue resolves)
Paris (FR / US-TX) · London (GB / CA-ON) · Birmingham (GB / US-AL) · Melbourne (AU / US-FL) ·
Frankfurt (DE / US-KY) · Cambridge (GB / US-MA) · Manchester (GB / US-NH) ·
Perth (AU / GB-Scotland) · Valencia (ES / VE) · Córdoba (ES / AR) · Kingston (JM / CA / US-NY)
