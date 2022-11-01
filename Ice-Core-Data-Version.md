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
- First row header cells are unmerged. Header label is placed in same column as subheader _value, or _id if _value is not existing. If netiher _value or _id exists, then the header label is place in the first cell of the unmerged cells.
- Added `eco-pool` tab to record eco properties measured on ice core pool.
- In `metadata-statoin`, changed salinity unit from PSU to - (unitless)
- In `snow`, added 'd_excess'
- In `list`, added: 'bare ice' as surface topography; 'porous', 'light sediment load', and 'heavy sediment load' as quality.


## V. 1.4.6
- Modified salo18 sheet. As d18O and dD are measured on the sample, dD columns _sample ID_ and _quality_ have been removed. Added column for 'd_excess_value'. _sample, _ID, and_quality are common for 'd18O', 'dD' and 'd_excess'
- Modified ECO sheet. As chlorophyl-a and phaeopigments are measured on the same sample, phae columns _ID, _volume and _quality are removed. Metadata _ID , _volume  and _quality  are common for 'chl-a' and 'phae'. 'chl-a' and 'phaeo' values are stored in their respective _value column.
- Modified `snow`. As 'd180' and 'dD' are measured on the same sample, 'dD_ID' and 'dD_quality' are removed. _sample, _ID, and_quality are common for 'd18O' and 'dD'. 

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