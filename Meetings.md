### 2022-02-?
#### Agenda
* Discuss issues and concerns raised in initial meeting

### 2021-02-02
#### Agenda
* Discuss pending issues, concerns or questions about the dataset
* Prepare/Draft a proposal to be presented to the next LoCo meeting, and during asynch consultation/feedback period
###### Participants
* Vince, Erwin, Timmy, Rally
###### Discussions
- Vince: This mapping project seems to require a lot of work. 
    > We should have a demo/workflow of how to map and tag the objects to be affected by this. [name=erwin]
- Timmy: Apart from osm.org, what other data consumers support man_made=bridge? 
    - [x] start page to document apps/data consumers that support man_made=bridge. 
        > during meeting, we quickly verified that Osmand and Organic Maps supports rendering and search for objects tagged with `man_made=bridge`. More tests [here](https://github.com/OSMPH/dpwh_bridges/wiki/Questions-and-Answers#osm-data-consumer-support-for-man_madebridge). [name=erwin]
- on changing bridge mapping convention and exceptions
    - Rally: historical bridge exception. keep a list, could be reviewed again after mapping effort
    - Timmy: where bridge connects highways with <u>different names</u>, the highway name should take the bridge name
    - Rally: the name on man_made=bridge outline can take the DPWH name, but name variants (e.g., loc_name, reg_name, etc) can still be used in the future (i.e. renamed by local authorities)
    - What if current bridge name doesn't match/disimilar to DPWH name?
        > May be prefixed with `was:` (e.g. `was:name=Tulay XYZ`) lifecycyle prefix for easier review in the future, and/or explain with annotation on object? [name=erwin]
- RBI lane count is probably outdated versus what's already OSM
    - Rally: is there AI to determine whether number of indicated lanes are feasible based on road width?
- On object names:
    - maybe nat_name should be as-is from DPWH, and the common name will be clean strings?
        > I don't think we should keep the DPWH string names "as-is", because they won't comform to accepted OSM conventions for naming objects (e.g. abbreviations, known typos, unnecessary technical text etc.). The likelihood of DPWH using this back in their system is very unlikely. [name=erwin]
        > Also, if they wish to conflate any name string cleaning we might do, there are many easier ways to do that with various GIS/scripting tools [name=erwin]
    - To minimize potential data degradation, `nat_name` is being recommended, so mappers don't inadvertently overwrite existing `name` tags added by local mappers. The value  will only be *copied* **IF** `name` key is empty.
    - *Example.* **DPWH: "Dumaguete North Rd (Jct Bais-Kabankalan-Negros Occ Bdry)"**
        - name=Dumaguete North Road
        - nat_name?
            - [ ] Jct Bais-Kabankalan-Negros Occ Bdry
            - [ ] Junction Bais-Kabankalan-Negros Occidental Boundary
            - [ ] Junction Bais-Kabankalan-Negros Occidental Boundary Road
            - [ ] Dumaguete North Road (Junction Bais-Kabankalan-Negros Occidental Boundary)
        - reg_name?
            - [ ] Bais-Kabankalan-Negros Occidental Boundary Road?
    - *Example.* **DPWH: "Ozamis City-Oroquieta City Road"**
        - `name` ?
            - [ ] Ozamis-Oroquieta Road
        - `nat_name` ?
            - [ ] Ozamis City-Oroquieta City Road
        - Timmy: we should not duplicate the values for name keys (e.g. name has the same value as nat_name, official_name, etc).
        - Erwin: Redundant information doesn't improve  value to OSM. Why should `nat_name` be kept as-is to directly correspond with RBI dataset? 
    - ==**This topic should be brought to, and widely discussed with, the OSM community**==
- Inferring `bridge:structure` per Timmy:
    - if BR_TYPE1=concrete ∴ `bridge:structure=beam`
    - if BR_TYPE1=Steel ∴ `bridge:structure=truss`
    - Is there a civil engineer we can ask to confirm this?
- Using `is_in` on bridges
    - Rally: what if bridge is located with border disputes, or between admin boundaries?
        > Boundaries are mostly missing in OSM, and we don't have OSM-compatible boundary layers to determine this. The is_in tag can support multiple place names, so it's possible for disputing LGUs  add their respective place names while dispute is unresolved. Example. Bgy X and Bgy Y with boundary dispute. Bridge may have: `is_in=Barangay X;Barangay Y;Municipality` [name=erwin]

