## Known issues
* `max_weight` values are not consistently available. Check street-level imagery (e.g. Mapillary, KartaView, or other OSM-compatible sources) for readable values
* Ortographic/Typographic errors on names. Names (of bridge, highway) don't exactly meet expected ortography (i.e. painted on bridges), e.g. Sucat Bridge vs Sukat Bridge.
* inconsistency of extrapolated bridge `lanes` values when used to set `lanes` for connected highway. For example, a bridge is built for 4 lanes, but highway only uses 2.

## Available fields

| Fields | Usable? | man_made=bridge object | highway=* object | notes |
|---|:---:|---|---|---|
| coordinates | ✔ |  |  | Location will be used to display a task, to help mapper determine where to find a possible bridge. Will not be added to OSM. |
| ISLAND |  |  |  |  |
| REGION |  |  |  |  |
| PROVINCE |  |  |  |  |
| DEO | ✔ | for `operator` key |  |  |
| CONG_DIST |  |  |  |  |
| ROAD_NAME | ✔ |  | use for `nat_name`, and/or `name` key? |  |
| LOCATION |  |  |  |  |
| BRIDGE_ID | ✔ | for `ref` key |  |  |
| BR_NAME | ✔ | for `name` key |  |  |
| BR_LENGTH | ✔ | use for `length` key |  |  |
| BR_TYPE1 | ✔ | infer `bridge:structure` and add to key: `material` (“reinforced concrete”,“steel”)  |  |  |
| BR_TYPE2 |  |  |  |  |
| YR_CONST |  |  |  |  |
| ACTUAL_YR | ✔ | use for `start_date` key |  |  |
| CONDITION |  |  |  |  |
| NUM_ABUTT |  |  |  |  |
| NUM_PIER |  |  |  |  |
| NUM_SPAN |  |  |  |  |
| BR_WIDTH | ✔ | use for `width` key |  |  |
| BR_LIFE |  |  |  |  |
| LOAD_LIMIT | ✔ | Use for key `max_weight`.  |  | Maximum physical load limit. |
| HT_OVER | ? |  |  | max_height:physical ? |
| HT_UNDER | ? |  |  |  |
| L_SDWALK | ? |  | infer for `sidewalk:both`  |  |
| R_SDWALK | ? |  | infer for `sidewalk:both` ? |  |
| NUM_LANES | ? |  | maybe used for `lanes` key. | Warning: OSM may already have better data |
| BNR |  |  |  |  |
| CROSSING |  |  |  | use info to describe the task, assist for hard-to-see mapper |
| BRGY | ✔ | combine with MUN and add to: `is_in` |  |  |
| MUN | ✔ | combine with BRGY and add to: `is_in` |  |  |
| REMARKS | ✕ |  |  |  |
| created_user | ✕ |  |  |  |
| created_date | ✕ |  |  |  |
| last_edited_user | ✕ |  |  |  |
| last_edited_date | ✕ |  |  |  |
| ROAD_SEC_CLASS | ✔ | infer for `designation` |  |  |
| SEC_ID | ✕ |  |  |  |
| SEC_LENGTH | ✕ |  |  |  |
| ROUTE_NO | ✔ | `ref` |  |  |
| MaxBRHT | ? |  |  | max_height:physical ? |
| MaxPierHT |  |  |  |  |
| COMMENTS | ✕ |  |  |  |
| n/a |  | `source=DPWH-RBI` | `source=DPWH-RBI` |  |