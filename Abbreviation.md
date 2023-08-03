## Variables
* $H_i$, H_i: ice thickness
* $H_d$, H_d: ice draft
* $H_f$, H_f: ice freeboard (computed as $H_f = H_i - H_d$)
* $H_s$, H_s: snow thickness
* $l_c$, $L_c$, L_c: ice core length
* $y_{top}$, $y_{sup}$: distance from vertical ice reference to the upper horizon of the section
* $y_{bot}$, $y_{low}$: distance from vertical ice reference to the lower horizon of the section
* $h_s$: height of section ($h_{s,i} = |y_{top} - y_{bot}|$
* $H_{s,i}$: snow thickness measurement $i$
* $H_{s,m}$: mean of all snow thickness measurement $H_{s,m}$

### Core references
* $v_{ref,loc}$: location of ice surface set as ice reference ('ice surface' or 'ice bottom')
* $v_{ref,dir}$: direction of vertical reference:
    * $down$: positive away from the sky
    * $up$: positive toward the sky
* $v_{ref,h}$: vertical offset from ice reference according to $v_ref_loc$, $v_ref_dir$, default $v_ref_h=0$

### Properties
* $S$, $S_b$: bulk salinity of section
* $T$: temperature
* $G$: conductance of material, independent of temperature; Inverse of resistance
* $\sigma$: conductivity of sea ice, dependent of temperature
* $T_\sigma$: temperature of sample at which conductivity was measured

### Ice age:
* FYI: First Year Ice
* SYI: Second Year Ice
* LI, NI: Lead Ice or New Ice

## Location
Nested list with generic location (1st indent) and specific location (2nd indent)

* BRW: Barrow
* UTQ: Utqiaġvik, formerly Barrow
    * MBS: Mass Balance Site, ocation of the mass balance site during the 10-year SIZONet project. Approximatively LAT LON
    * CS: Chukchi Sea
    * BS Beaufort Sea
    * EL: Elson Lagoon
* SVL: Svalbard
    * KG: Kongsfjorden
    * RF: Rijpfjorden
* LAB: Laboratlaboratory / artificial grown sea ice
    * CRREL: Cold Region Research and Engineering Laboratory, Hanover, New-Hampshire
    * UAF: University of Alaska, Fairbank
* PS122-LN_WN-DN-: MOSAiC Expedition
    * FYI: First year ice site  
    * SYI: Second year ice site
    * LN: Leg number
    * WN: Week number
    * DN: Deployment number according to DSHIP, also known as event ID
* SID: SIDEx Expedition
    * BS: Beaufort Sea 