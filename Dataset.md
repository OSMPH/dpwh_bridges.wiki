## Known issues
* `max_weight` values are not consistently available. Check street-level imagery (e.g. Mapillary, KartaView, or other OSM-compatible sources) for readable values
* Ortographic/Typographic errors on names. Names (of bridge, highway) don't exactly meet expected ortography (i.e. painted on bridges), e.g. Sucat Bridge vs Sukat Bridge.
* inconsistency of extrapolated bridge `lanes` values when used to set `lanes` for connected highway. For example, a bridge is built for 4 lanes, but highway only uses 2.

## Dataset fields

| Fields | Add/Conflate/Extrapolate to OSM | tag |
|---|:---:|---|
| coordinates | ✗ |  |
| ISLAND |  |  |
| REGION |  |  |
| PROVINCE |  |  |
| DEO | 🗸 | `operator` |
| CONG_DIST |  |  |
| ROAD_NAME | 🗸 | highway's `nat_name`, and/or `name` |
| LOCATION |  |  |
| BRIDGE_ID | 🗸 | `ref` |
| BR_NAME | 🗸 | name (on `man_made=bridge`) |
| BR_LENGTH | 🗸 | `length` |
| BR_TYPE1 | 🗸 | `material` |
| BR_TYPE2 |  |  |
| YR_CONST |  |  |
| ACTUAL_YR | 🗸 | `start_date` |
| CONDITION |  |  |
| NUM_ABUTT |  |  |
| NUM_PIER |  |  |
| NUM_SPAN |  |  |
| BR_WIDTH | 🗸 | `width` |
| BR_LIFE |  |  |
| LOAD_LIMIT | 🗸 | `max_weight` |
| HT_OVER | ? | `max_height:physical` ? |
| HT_UNDER |  |  |
| L_SDWALK | ? | infer for `sidewalk:both` ? |
| R_SDWALK | ? | infer for `sidewalk:both` ? |
| NUM_LANES | 🗸 | `lanes` |
| BNR |  |  |
| CROSSING |  |  |
| BRGY | 🗸 | append to: `is_in` |
| MUN | 🗸 | append to: `is_in` |
| REMARKS |  |  |
| created_user |  |  |
| created_date |  |  |
| last_edited_user |  |  |
| last_edited_date |  |  |
| ROAD_SEC_CLASS | 🗸 | infer for `designation` |
| SEC_ID |  |  |
| SEC_LENGTH |  |  |
| ROUTE_NO | 🗸 | `ref` |
| MaxBRHT | ? | `max_height:physical` ? |
| MaxPierHT |  |  |
| COMMENTS |  |  |
