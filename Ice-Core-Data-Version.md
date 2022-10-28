TODO: find a common quality control flag system with team ECO and ICE of MOSAiC.

## TODO:
- Updated entries in the texture tab according to the discussion within the MOSAiC group. Rename texture tab to stratigraphy
- Insert texture tab for quantification of thin section according to MOSAiC Ice Gallery project
- Check if header parsing function works on triple row headers in tab `ct`
- Rewrite snow data parser
- Change salinity unit from PSU to non-unit 
- ECO tab: unmerged "Melted Value"
- Seawater: add d_excess
- density-densimetry remove vertical bar in-between cells F1:G1
- TODO: if degree are decimal, then change minute and second from 0 to N/A
- TODO: `metadata-station`: rename rename water to seawater for water temperature and water salinity
- TODO: `metadata-station`: change seawater salinity from PSU to - (unitless)

## V. 1.4.7
- Added `eco-pool` tab to record eco properties measured on ice core pool.
- Minor modification in multiple tabs to homogenized headers formatting, and allow parsing with the updated header parsing function.
- In `list` tab, added: `bare ice` as surface topography; `porous`, `low sediment load`, and `heavy sediment load` as quality.
- Modify salinity unit from PSU to unitless (-) in `metadata-station` sheet.

## V. 1.4.6
- General modification in header for temp, ECO, and salo18 sheet: in the header row merged cells of property have been unmerged. The property name is now display above the _value_ subheader of the properties. This will be extending to the other sheets (TM, snow, sackhole, seawater, density..., sediment, ct)
- Modified ECO sheet. Since chl-a and phae are measured on the same sample, phae columns _sample ID_, _volume_ and _quality_ have been removed. Columns _sample ID_ , _volume_  and _quality_  are common for chl-a and phae. Chlorophyl-a, respectively phaeopigments values are stored in their respective _value_ column.
- Modified salo18 sheet. Since d18O and dD are measured on the sample, dD columns _sample ID_ and _quality_ have been removed. Columns _sample ID_ and _quality_ are now common for d18O and dD. d18O, respectively dD, and d_excess values are stored in their respective _value_ column.

## V. 1.4.5
- Minor formatting in `metadata-station`
- Move unit from column D (D42, D43, D44) to column B (B42, B43, B44) in 'weather' section of `metadata-station` 
- Added umol/m2s as unit for PAR reading in column B45 and B46 in 'weather' section of `metadata-station` 

## V. 1.4.4
Modification of the MOSAiC template (1.3.1 - 1.4.3) for the MOSAiC follow-up spring field campaign in Utqiaġvik during the Spring 2021 which included trace metal measurement in sea ice, seawater, snow, brine.
- Added `TM` tab for specific trace metal core
- Added diameter measurement in 'density-volume' sheet
- Added 'd18O' and 'dD' property (ID, value, quality) and remove 'nutrient_volume' in `sackhole` property tab

## V. 1.4.3
- Added 'water salinity' metadata under 'water temperature' in 'ice temperature' section of `metadata-station` 
- Updated 'wind orientation' to 'wind direction' in 'weather information' section of `metadata-station` 
- Added `sackhole` tab for brine collected in sackhole

## V. 1.4.2
- Update `tex` property tab: header for subheader 'section' changed from 'stratigraphy' to 'core'

## V. 1.4.1
- Ice core geometrical reference for ice, snow and seawater is defined by core in `metadata-core`
- Update `metadata-coring` property tab to `metadata-station`

## V. 1.3.1
- Template modified during Leg 1 of the MOSAiC expedition by Marc Oggier. It was used later during Leg 2 and 3.

## V. 1.2
- Template prepared for the MOSAiC expedition to store ice core data version.