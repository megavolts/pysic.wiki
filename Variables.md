
## Variable

### salinity
- salinity [ppt or g/kg] : salinity of the solution 
- conductivity  [mS/cm] : conductivity of the solution at any temperature
- conductivity temperature [°C] : temperature of the solution  when conductivity is measured
- specific conductance [mS/cm] : temperature compensated conductivity; reference temperature is T = 25 °C. Also known as temperature compensated conductivity [1] (Defined by YSI)

### temperature


#### Flagging scheme:
Temperature measured are flagged according to:
- information recorded at time of measurement in the field
- large deviation from a "smooth profile". During the growth season, the smooth profile is a linear regression of the whole temperature profile. During the spring, it flags any large deviation from a moving average over 4 or 5 points.
- any measurement above 0 °C
- temperature profile measured from the warmer to the colder ice core extremity have at most a likely good flag due to bad practice. 

## Flags:
- 0: unchecked
- 1: good
- 2: likely good
- 3: likely bad
- 4: bad


## Abreviation
- ms : milliSiemens
- cm : centimeter
- °C : degree Celsius


### Sources
[1]: https://www.ysi.com/File%20Library/Documents/Manuals%20for%20Discontinued%20Products/030136-YSI-Model-30-Operations-Manual-RevE.pdf