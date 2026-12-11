---
title: >
  Vaillant Heat Pump: Scheduling Heating Cycles
tags: heat-pump home-assistant
---

[Last time]({% link _posts/2026-11-16-vaillant-heat-pump-shoulder-season.md %}), I figured out how to trick the heat pump into running my perfect minimum energy heating cycle. Now I need to figure out *when* would be best to run those cycles. Currently, I schedule entirely on room influence. When the current temperature is too low, start a heating cycle. When the the current temperature is too high and the cycle has been running for at least 40 minutes, end it. 

We can do better.

# Long Cycles

I've already established that a heating cycle needs to last at least 40 minutes to amortize the startup costs. Should there be a maximum length too?

{% include candid-image.html src="/assets/images/heat-pump/long-cycle-declining-cop.png" alt="Declining COP over a long cycle" %}

The heat pump is more efficient at low flow temperatures. I go to a great deal of effort to stop the heat pump from ramping up the flow temperature too quickly. However, it will keep climbing over time until it reaches the minimum temperature it can sustain running at the lowest possible compressor modulation. 

I get a COP well over 5 early on in each heating cycle, falling below 5 after an hour or so. The COP continues falling gently as the heat pump uses more electrical power to sustain the higher flow temperatures. COP stabilizes around 4.5 once flow temperature stops rising. 

I experimented with ending heating cycles when flow temperatures get too high. I cap the target flow temperature at 30°C and let the Vaillant energy integral end the cycle and then restart once the flow temperature has fallen back (typically around 23°C).

The problem is that you're ending the cycle before you've delivered enough heat, so you don't want to wait too long before restarting. Even with 20-30 minutes off time, the flow temperature doesn't drop far enough. It falls back about the same amount as the initial ramp up at the start of the cycle. 

You go through all the shutdown and startup costs to end up in a steady state no more efficient than when you stopped. In the end I decided it was best to let each cycle last as long as it needed to deliver the required heat. 

# Night Time

We prefer a cool house at night when sleeping. We have a setback at 21:00 so that the house is cooling down when we go to bed an hour or so later.  This fits in well with our cheap overnight electricity tariff which starts at 23:30.

The heat pump will cycle on and off as required to maintain the lower temperature and then ramp up once the setback ends. In the middle of all that we have a scheduled overnight DHW run. Ideally, the DHW run would start at the end of a heating cycle. Starting a hot water cycle with the heat pump already running with a flow temperature over 30°C is much more efficient than starting from scratch and ramping up. 

Rather than leaving it to chance, let's schedule the heating. There's no point having the heating cycling on and off while we're asleep. Turn the heating off at 21:00. Schedule one long heating cycle that will replace the heat lost and segue into the DHW run with the heating flow temperature at its high point. At the end of the DHW run, we segue back to heating, dumping all the excess heat from the DHW circuit into the heating circuit.

All I have to do is predict how much heat will be needed and start the cycle at the right time to deliver that heat while running the heat pump at the minimum compressor level. 

# Predicting Overnight Heating Demand

In principle, it's simple enough. 

```
Heat = Sum((InsideT - OutsideT) * HeatLoss)
```

I can use a weather forecast to get expected outside temperature for each hour between 21:00 and 5:00 (just after the DHW run starts). According to my Heat Geek design document, my house's heat loss is 300W/°C. I know what temperature I want it to be inside. All I have to do is calculate `(DesiredT  - OutdoorT) * HeatLoss` for each hour and add it all up to get the heat I'd need to maintain the house at the desired temperature.

My 7kW Vaillant Arotherm plus heat pump typically outputs 3000W of heat when running at minimum compressor modulation. I divide the forecast heat demand by 3000W to get the number of hours I'll need the heat pump to run for, which in turn gives me the time when the heating cycle needs to start.

# Home Assistant Implementation

* Do all the calculations in a template and put result in a variable that other actions can use
* Define variables action lets you define multiple variables

```yaml
variables:
  variable1: "First value"
  variable2: "second value"
```

* First try was to put template logic at top of yaml then return results by defining as many variables as I needed to capture everything
* Didn't work. Action expects explicit yaml for variable definitions with separate templates allowed for each value.
* Have to put all the logic in a value definition and return output of template as a single variable

{% raw %}

```yaml
variables:
  output: >
    {% set v = 0 %}
    {# Calculate whatever v should be #}
    {{ v }}
```

{% endraw %}

* Have to respect indentation of outer structure and indent each line twice
* Visual editor keeps removing line breaks making it hard to manage

# Results

* Gives me twice as much heat, compared with what I put in by running a heat cycle whenever inside temperature drops too low
* For first trial dropped heat loss to 150W but compensated by using apparent temperature in forecast to try and factor in effect of wind
* Still too much
* Looked in detail at model for calculating apparent temperature. Looks at expected heat loss from your face when walking at 3mph.
* Always lower than air temperature, even when no wind, like last night. Not appropriate.
* Conversely during the last storm that came through, could barely maintain overnight temperature while generating 41kWh of heat over 8 hours at 7C outside
* That's 730W per degree using 14C cutoff

# Heat Loss Calculation

* [Heat Loss](https://www.heatgeek.com/articles/heat-geeks-guide-to-understanding-heat-loss-calculations) per degree = Fabric Loss + Air Change Loss
* Fabric Loss = Sum(Surface Area * U value) for all external walls/roofs/floors/doors/windows
* Air Change Loss = Volume of Air * ACH * 0.33 where ACH = Air Changes per Hour
* Heat Geek Design provided to me just gives final heat loss figure + heat loss for each room
* Don't have volume, surface area or U values used so can't see how accurate 300W figure is, or balance between air loss and fabric loss
* The internet says a house like mine (1930s semi with cavity wall insulation + double glazing) is typically one third air loss, two thirds fabric loss
* UK guidance suggests using an ACH of 1.5 for older houses. Latest thinking says this can be a significant overestimate and upgraded house like mine could be as low as 0.5.
* High wind has a big impact on ACH for older houses, in worst cases going as high a 6.
* Looking at plans for my house I reckon volume is about 200m3, which is 66W with an ACH of 1
* If I assume 0.5 ACH in the still conditions where I "measured" actual 150W per degree heat loss, ends up with 33W air loss, 117W fabric loss, potential heat loss range of 150W to 513W depending on wind
* If I go with rule of thumb that air loss is a third I get 50W air loss, 100W fabric loss (ACH=0.75) with a possible range of 150W to 496W
* If Heat Geek used the standard guidance of ACH 1.5, that would give 100W air loss and with the thirds rule of thumb 200W fabric loss which is suspiciously on the money for the 300W figure.
* Another quick snapshot this morning in still conditions with no significant solar gain has 8kWh of heat generated over 6 hours at 8C outside. Which is 220W per degree with a 14C basis.
* 13.49kWH over 12 hours at 8C outside -> 187W
* 6kWh over 12 hours at 9C outside (6pm->6am) -> 100W (significant solar gain during day, could heat have lingered in fabric?)
* Where does 14C cutoff come from? It's to allow for heat generated by occupancy. Assumption is you get 3 degrees for free. If its 14C outside, it'll be 17C inside without any additional heating. With a 300W loss, that's 900W of occupancy heating, which seems high. However, does seem to work in practice.
* Human body produces about 100W, with 3 occupants that's 300W. Base electrical load for house is about 200W. Overnight figure (when heat pump not running). Fridge, freezer, lots of devices on standby. Ultimately all of that energy is converted to heat.
* Let's assume 500W for occupancy. That's 166W per degree for a 14C cutoff.
* That's nicely within the "measured" range of heat loss that I'm seeing in still conditions
* With 0.5 ACH, would break down as 33W air loss and 133W fabric loss. 
* Fabric loss calculation depends on knowing U values. In practice have to use best guess values for type of building construction, erring on the side of caution. Typically 20-50% too high. 200W is a 50% increase on 133W, so still within the realms of plausibility.
* Gives me a range of heat loss between 166W and 529W.
* Let's look at data from storm again. We have 41kWh heat generated over 8 hours at 7C. That's 5.1kW per hour, or 5.6kW including occupancy. With a 10C deltaT between inside and outside, we get 560W heat loss. Close enough to my expected maximum of 529W given margin of error in my "measurements".

* Total emitters (all steel rads) output 11710W at dt50 (radiator 50C hotter than room temperature)
* Plug that into a [heating calculator](https://heatpumptools.co.uk/radiator-flow-temperature-calculator/) with my 6110W heating requirement and it suggests a flow temp of 49.8C for design temp of -3C outside.
* Looking back at last winter, heat pump actually ran with flow temp of about 38C at -3C
* If I reduce heat loss in calculator by `166/300`, it gives me a flow temperature of, drum roll please, 38.5C.
* My installer recommended a heat curve of 0.7 which is where I've settled. If this was based on design, why is flow temp so much lower?
* Using equation that calculates flow temperature given Vaillant Heat Curve and inside and outside temperatures
* `TFlow = a * (HC * (Tset - Tout))^b + Tset` where `a = 2.55` and `b=0.78`
* A heat curve of 0.7 would give 37C at design temperature
* Which suggests installer knew that calculated heat loss was a massive overestimate. You'd need a heating curve of 1.3 to get a flow temperature of 49.4C.

* Loss=166W, TFlow=38.7C, HC=0.7
* Loss=300W, TFlow=50.6C, HC=1.25
* Loss=500W, TFlow=65.1C, HC=2

* Max target flow temperature set to 55C. If we get a super cold day that is also blowing a gale, we have a wood burner to top up heat
* To a first approximation, ACH [scales linearly](https://industrialmonitordirect.com/blogs/knowledgebase/estimating-building-air-exchange-as-wind-speed-changes) with wind speed. `ACHactual = ACHref * Vactual / Vref`
* UK guidance uses 4.5m/s (16 kn/h) as basis for ACH in heat loss calculations
* Also matches observed experience of minimum heat loss below this speed
* Use ACH=0.5, Speed = 16km/h as basis. Anything below that speed also uses ACH=0.5. Anything above that speed scales ACH linearly. 
* Updated heating forecast logic for overnight runs and extracted as a separate script to make it easier to test/manage

# Home Assistant Implementation

* Define fields for start and end times so you can calculate forecast over any time you want

```yaml
fields:
  start:
    selector:
      datetime: {}
    name: Start
    required: true
  end:
    selector:
      datetime: {}
    name: End
    required: true
```

* Selector defines input control shown in form when you run script manually
* Each field has a name and a key. Key defaults to lower case version of name.
* Can access value of field in any template in the script
* Docs bit vague on how you do that
* First thought was as a variable using the key name
* Put a test case together, ran the script and got error message that `start` was undefined
* Wasted an awful lot of time trying to figure out how to get hold of field values
* In the end seems to be some sort of bug when manually running the script. When you run it, form pops up to set field values with button to run actions.
* Typically first run after making a change it runs as if you didn't set any values in the UI. Run it again and `start` variable is defined and it works.
* My script compares a `datetime` from the forecast with `start` and `end` to see if it's relevant
* Kept getting type errors in comparison
* Whatever selector you use, field values are passed through as strings. You need to add an `as_datetime` filter.
* The `datetime` produced by a field selector doesn't include a timezone. The `datetime` from the weather forecast does. I had to use `as_local` to add the local time zone to the field value before I could use it in a comparison.

* Lots of ideas on how I can reuse script: schedule heating during the day, deciding when to use normal heating, adjusting heat curve to match wind
* Want to calculate and return a few different things from the script
* Should be easy. Response from script is a key/value map that gets assigned to a variable in the calling automation
* You define the response by assigning it to a variable and specifying the variable name to return in the Stop action
* So back to figuring out how to write a template that defines multiple variables in a Define Variables action
* A key/value map variable looks like this

```yaml
variables:
  response:
    key1: "First value"
    key2: "second value"
```

{% raw %}

* I went down a rabbit hole trying to first define a `run` variable that contains multiple values from my forecast template, then using per key templates to extract the appropriate value from `run`.
* Pulling my hair out trying to build a json string value in `run` that `from_json` would accept.
* Kept ending up with double quoted strings
* The trick is to use `{% set %}` and `{% endset %}` around the JSON and then return the defined variable
* To my surprise, Home Assistant parses the JSON automatically and defines a variable with the corresponding key/value map
* Or maybe HA is parsing as python literal maps and arrays which just happen to have same syntax as JSON?

```yaml
variables:
  result: >
    {# Calculate sum=9.2 and count=8 using Jinja variables #}
    {% set ret %}
    { 
      "heat_kwh": {{ sum }}, 
      "count": {{ count }} 
    } 
    {% endset %} 
    {{ ret }}
```

{% endraw %}

*  Results in 

```yaml
variables:
  result:
    heat_kwh: 9.2
    count: 8
```

* Good test of solar gain, November 10th. Blue sky and sunshine all day. No wind. Between 2°C and 5°C outside.
* Heating cycle ended at 10am and then had enough solar gain to keep house warm until 3pm
* Average temperatures for each hour 2.5, 3.5, 4.5, 5 and 5. House at 17°C.
* Two people in the house, so assume 400W from occupancy.
* Heat loss should be `(14.5 + 13.5 + 12.5 + 12 + 12) * 166Wh - 5 * 400Wh = 8.7kWh`
* Calculating solar gain from building orientation and glazing is complex. Use generation from solar panels as a proxy.
* Generation from solar panels during this time is 4.8kWh. So, can use forecast solar generation * 1.8 as an estimate for solar gain.

| Heat Curve | Design Flow Temp |
| 0.6 | 34.7 |
| 0.65 | 35.9 |
| 0.7 | 37.0 | 
| 0.75 | 38.1 |
| 0.8 | 39.2 |
| 0.85 | 40.2 | 
| 0.9 | 41.3 |
| 1.0 | 43.4 | 
| 1.6 | 55.1 |

* Heating Calculator: design heat loss = 20*heat loss, -3C design outside, 17C room temp, heating balance temp set to get constant gains of 500W (e.g. 14C at 166W), flow return deltaT=5

| Heat Loss | Design Flow Temp | Heat Curve |
| 150 | 34.8 | 0.6
| 160 | 35.7 | 0.65
| 166 | 36.2 | 0.65
| 170 | 36.5 | 0.7
| 180 | 37.5 | 0.7
| 190 | 38.4 | 0.75
| 200 | 39.2 | 0.8
| 250 | 43.5 |
| 300 | 47.4 | 
| 350 | 51.3 | 
| 400 | 55 | 

* Trying to work out what heat curve will produce required heat over forecast period
* Required heat already takes constant gains into account
* Treat heat curve logic as machine that will produce `x * deltaT` watts
* Vaillant logic doesn't handle constant gains apart from turning off heat pump at threshold outdoor temperature
* Rerun calculation *without constant gains* to get design flow temp for given value of `x`
* Calculate total `deltaT` over forecast period, then `x = heat required / total deltaT`

| Heat Loss | Design Flow Temp | Heat Curve |
| 150 | 37 | 0.7
| 160 | 37.9 | 0.75
| 166 | 38.5 | 0.75
| 170 | 38.8 | 0.8
| 180 | 39.7 | 0.8
| 190 | 40.7 | 0.85
| 200 | 41.4 | 0.9
| 250 | 45.5 |
| 300 | 49.4 | 
| 350 | 53.2 | 
| 400 | 56.8 | 
| 450 | 60.3 |
| 500 | 63.8 | 

* Overnight run 17 Nov
* Heat Required 17.5kWh
* Calculated heat curve 1.1
* Heating much too quickly
* Dropped heat curve to 0.85 at 1:48, then to 0.75 at 2:16
* Still generated 18.438kWh overall

| Time | Current Temp | Desired Temp | Outside Temp | DeltaT | Heat Generated | Target Flow Temp | Average Flow Temp | Flow Temp Profile | Steady State
| 23:30 | 15.8 | 15 | 1.7 | 6 (startup) | 3.311 | 35.67 | 29.5 | 15 -> 37 | Ramping up
| 00:00 | 15.6 | 15.5 | 1.6 | 2.56 | 1.858 | 36.9 | 35.9 | 37 -> 34.8 | Ramping down
| 00:30 | 16.3 | 15.5 | 1.6 | 2.24 | 1.633 | 36.9 | 34.8 | 34.8 | 850W -> 35.0 -> 3150W
| 01:00 | 16.4 | 16 | 1.6 | Defrost | 1.950* | 36.42 | 34.8 | 34.8 -> 14.5 -> 38.3 | Defrost
| 01:30 | 16.6 | 16 | 1.3 | 2.14 | 1.599 | 34.28 -> 32.58 | 36.4 | 38.3 -> 34.8 | Ramping down
| 02:00 | 16.8 | 16.5 | 1.0 | 1.82 | 1.022* | 35.55 -> 33.78 | 32.1 | 34.8 -> 12.9 -> 34.5 -> 32.9 | 700W -> 34.2 -> 2550W
| 02:30 | 16.9 | 16.5 | 1.0 | 1.84 | 1.722 | 33.78 | 33.7 | 34.6 -> 34.5 -> 33.3 -> 34.3 | 660W -> 33.2 -> 2550W
| 03:00 | 16.9 | 17 | 0.8 | Defrost | 1.773* | 34.89 | 33.0 | 34.3 -> 8.6 -> 37.0 | Defrost
| 03:30 | 16.9 | 17 | 0.7 | 2.23 | 1.585 | 34.97 | 35.3 | 37.0 -> 34.6 | 820W -> 34.5 -> 3100W
| 04:00 | 16.9 | 17 | 0.7 | 2.24 | 1.457 | 34.97 | 32.9 | 34.6 -> 13.9 -> 36.0 | 820W -> 34.5 -> 3100W
| 04:30 | 17 | 17 | 0.8

* Active mode reducing flow temp when current temp above desired
* Still more heat than needed judging by rate of temperature increase
* Assumed deltaT of 5 at design temp of -3°C when using heating calculator to determine flow temp for given heat output
* Biggest deltaT I saw was 2.24 at 0.7°C with a flow temp of 34.5°C. Not convinced we'll actually see 5 at -3°C
* Try redoing calculation with 0.7°C as design temperature, then adjust heat loss until we get 34.5°C out.
* Get 168w/k heat loss
* Heat Curve at 0.7°C design temperature

| Heat Curve | Design Flow Temp | Heat Loss
| 0.6 | 32.1 | 137
| 0.65 | 33.1 | 150
| 0.7 | 34.0 | 162
| 0.75 | 35.0 | 175
| 0.8 | 35.9 | 187
| 0.85 | 36.8 | 200
| 0.9 | 37.7 | 212
| 0.95 | 38.6 | 225
| 1.0 | 39.5 | 238
| 1.05 | 40.4 | 251
| 1.1 | 41.2 | 263

* How does that compare with actual measured heat output at steady state? What heat curve and heat loss coefficient would that correspond to?
* Steady state is when flow temp, heat output and outside temperature (OAT) have all been stable for an hour. Then take values in the middle of the hour.
* `HLC = output / (17-OAT)`
* Heat Curve is one whose calculated flow temp is closest to actual
* Heat curves are spaced so that flow temperatures for neighbouring curves are about 1°C apart
* HC error is value to add to calculated flow temp to get actual
* Ordered by heat curve, then HLC for samples with same heat curve

| Outside | Flow Temp | DeltaT | Output | Heat Loss Coefficient | Heat Curve | HC Error | Comments
| 1.6 | 30.9 | 1.90 | 2550 | 166 | 0.55 | 0.4
| 1.9 | 32.5 | 2.02 | 2800 | 185 | 0.65 | 0.36
| 0.5 | 34.03 | 2.29 | 3190 | 193 | 0.7 | -0.16
| 1.9 | 32.99 | 2.17 | 3000 | 199 | 0.7 | -0.05
| 3.4 | 31.96 | 2.00 | 2760 | 203 | 0.7 | 0.17
| 3.4 | 32.12 | 2.02 | 2790 | 205 | 0.7 | 0.33
| 0.7 | 34.5 | 2.24 | 3100 | 190 | 0.75 | -0.47
| 5.8 | 31.9 | 1.89 | 2630 | 235 | 0.85 | 0.11
| 2.7 | 35.42 | 2.45 | 3400 | 238 | 0.9 | -0.29
| 1.7 | 38.13 | 2.84 | 3960 | 259 | 1.0 | -0.28
| 3.6 | 31.3 | 2.0 | 2700 | 208 | 0.7 | 0.02 | 26-11 grey, no wind, damp, 75% humidity
| 4.3 | 32.11 | 2.0 | 2800 | 224 | 0.8 | 0.05 | 25-11 grey, 20km/h wind, damp, 75% humidity
| 3.3 | 32.09 | 2.0 | 2775 | 209 | 0.75 | 0.15 | 24-11 cloudy, 16km/h wind, damp, 89% humidity
| 1.7 | 31.96 | 2.0 | 2775 | 183 | 0.65 | -0.16 | 23-11 cloudy, 13km/h, 81% humidity

* Reality is messy so some outliers (e.g heat curve 0.75 with smaller HLC than the heat curve 0.7 samples)
* Heating Curve logic apparently implemented using lookup tables. Wouldn't be surprised if inputs and outputs rounded to nearest 0.5°C. Another source of errors.
* Feel confident about the heat curve 0.7 values. Nice error bracket. Happy to go with actual HLC of 200W for 0.7 heat curve.
* Actual HLC is higher than all the calculations I tried. 
* For 0.7 heat curve I calculated 150, 162, 166 and 170.
* Makes sense if you think about what the heating calculator is for. Used by heating engineer to size radiators for each room. If like rest of heat loss calculation, will be conservative.
* Explains why heating overnight so over the top
* How come heat curve of 0.7 worked last winter if actual HLC for house is 166W?
* I initially ran in inactive mode and tried dialling in the curve. Reduced it to 0.55 at one point but kept running in days house too cold.
* Based on measurements in table above 0.55 is right for a HLC of 166W. However, that only applies in light wind. On a windy day, ACH will be higher and could easily need 200W or more.
* In the end I went back to 0.7 and Active mode. Active mode adjusts flow temperature by [up to 3°C](https://energy-stats.uk/sensocomfort-room-temp-mod-inactive-active-or-expanded/#More_Inactive_versus_Active), which is equivalent to 3 steps of heating curve. i.e. Active mode and heat curve of 0.7 effectively adjusts heat curve between 0.55 and 0.85.

# Defrosts

* Never thought I'd be running in shoulder mode when defrosts happen
* Defrost effectively starts the heating cycle again, taking flow temperature down to 15°C or less
* Current logic only moves target temperature up. After defrost, heat pump's logic ramps up quickly to get back to where it was. Inevitably overshoots by a couple of degrees and ratcheting target temperature higher.
* Have a limit of 700W where I stop increasing, but still not ideal
* Interestingly, the crazy ramp means the heat pump ends up putting out more heat than without the defrost (at terrible efficiency)
* Updated my heat pump state template sensor to distinguish between Active and Defrost states. Defrost if enough power for heat pump to be active but return temperature is higher than flow.
* During the day I don't need the aggressive ramp up. Treat end of defrost like a new heating cycle and reset target.
* Can add 10% margin when deciding between shoulder or normal heating to account for possibility of defrosts. Continuous minimum running only needed below 2°C outside, so definitely in defrost territory when at the limit.
* For overnight running where we want to hit temperature at fixed time, can still ramp up aggressively to get back what we lost. Probably try tempering a little, setting target to ramp to a couple of degrees below target to allow for overshoot.

# Scheduling

* Divide day into three periods
  * Overnight: 21:00 - 5:00
  * Day: 5:00 - 15:00
  * Evening: 15:00 - 21:00

* Overnight have heating turned off from 21:00 to 23:30 (Eco setback mode)
* Need to add enough heat to get house back to temperature by 4:40 when DHW run starts before cheap rate ends at 5:30
* Run forecast to predict heat needed and then work out when minimum modulation run needs to start to deliver heat required
* If earlier than 23:30 turn the heating on instead. Adjust heat curve so that it delivers required heat.
* Heating schedule set up to gradually go from 15°C to 17°C over course of the night
* Work out `DesiredTemp - OAT` for each hour and sum up
* Divide total heat required by sum to get heat loss coefficient needed
* `HeatCurve = 0.7 * HLC / 200`

* During day expect OAT to climb with possibility of solar gain
* Use forecast to predict total heat needed, compare with heat delivered at minimum modulation + solar gain
* Allow a 10% margin in case of defrosts. Heat pump first runs continually at 2°C so definitely in defrost territory if close to limit.
* Otherwise turn heating on and select heat curve
* Not trying to put exact amount of heat in each hour. Happy to dip below target first thing in morning knowing house will catch up during day.

* During evening expect temperature to fall with negligible solar gain
* Same routine to choose between shoulder mode and heating

# Initial results

* One overnight full heating run since latest changes, day and evening have all been shoulder mode
* Forecast for overnight run was

```yaml
heating_forecast:
  heat_kwh: 17.032
  hours: 8
  elec_kwh: 4.066
  heat_loss_wk: 166
  output_kw: 2.616
  tempdelta: 126.7
  temperatures:
    - 1.5
    - 1.7
    - 1.6
    - 1.4
    - 1.3
    - 1
    - 0.1
    - 0.7
```

* Running at minimum would have required 22:30 start
* Delivering same heat required in 5.5 hours starting at 23:30
* Calculated heat curve bumped up to 0.75
* Actual heat delivered was 17.1kWh achieving an indoor temperature of 17.1°C when the hot water cycle started
* Happy with that, especially as there were 4 defrosts overnight
* Still in active mode so will adjust if my forecast is a little off
* Ramp up at start can be very aggressive
* Turned on noise reduction mode from 23:30 to 00:30 to mitigate
* Risky to leave it on for entire run as risks of not delivering enough heat in really cold weather and not having enough power to fully defrost if conditions are really bad
* Also try to limit aggressive ramp up by stepping target temperature by 0.5°C every hour so or. 

# Alternative Heat Cycle Implementation

* Instead of having explicit threshold helper to trigger on, create a template sensor `FlowTempErr = FlowTemp - MinFlowTemp`
* Can then create trigger on `FlowTempErr > 0.3` and get rid of helper
* Easy to add multiple triggers on different thresholds. 
* `FlowTempErr > 1.3` when driving down to minimum modulation.
* `FlowTempErr < -1.0` to handle dips and flow temp dropping as modulation drive down
* Could create an integral sensor over `FlowTempErr` and have my own energy integral. Adjust flow temp if integral about to overflow.
* Need some shenanigans to reset integral whenever heating starts

# Thermal Mass Effects

* House acts as heat battery, smoothing out temperature when heat pump cycles
* After a few days of sustained cold weather (continuously under 5°C) noticed that scheduled heating not enough to keep house warm
* Heat loss suddenly much higher than previously measured. Light wind heat loss up to 240W compared with previous 166W.
* Typically takes 3-5 days for thermal mass of house to fully cool down
* Seeing increase in heat loss over a similar number of days
* Lots of possible reasons why insulation could perform worse
* We have cavity walls filled with loose polystyrene beads
* Once outer brick leaf gets properly cold the steep temperature gradient drives air currents through and around beads carrying heat away more quickly
* Beads can settle, leaving gaps at the top of the wall. Once upper walls cool down, cold air drops down the inner face of the wall (thermal bypass)
* Adjusted my heat loss prediction to take thermal mass effects into account
* Use a "Cold Mass Effect" counter with a range from 0 to 100
* Increment the counter every hour that temperature is below 5°C, decrement the counter every hour that temperature is above 7°C. Expect I'll adjust thresholds over time as I get more data on how house behaves.
* Counter will go from 0 to 100 after four properly cold days. In contrast will sit between 0 and 10 if cold overnight but mild during the day.
* Increase expected fabric heat loss by `counter/200`, i.e. up to 50%. Also something I expect to adjust.

# Automated Spot Heat Loss Measurements

* Manual samples are time consuming to collect and a little subjective
* Can I automate?
* Looking for period where indoor temperature stays stable, showing that heat generated matches heat loss
* For manual sample I needed indoor temperature, outdoor temperature and heat generated to be stable over an hour so that I could take representative sample.
* For automation only need indoor temperature stable if I can measure average outdoor temperature and heat generated over hour.
* Make use of HA statistics recorder
* Use Get Recorder Statistics action to retrieve stats over a time period. 
* Stats are combined and grouped over 5 minute, hour, day, week, month or year periods.
* Same backend code that powers statistics graph card
* Values are returned for each period between start and end. Start and end need to be aligned with the grouping periods or you'll have incorrect data.
* Annoyingly isn't an action for the backend code used by the statistic card. That code combines everything into a single value over the requested time period, using appropriate size grouping periods and summing up internally.
* To keep things simple I started with an automation that runs every hour, looking at the previous hours stats. Updates heat loss helper if the data is stable enough.
* Later refactored as a trigger based template sensor so that measured heat loss values would be saved in long term stats. Surprised that you can write template sensor that uses arbitrary triggers and runs actions. You can, but can't use UI editor. 

# Average Heat Loss

* Integral sensor to sum up temp delta over time
* Can use stats card to show heat generated over time period and another for corresponding temp delta
* Over long enough time (days/weeks) keeping house at stable temperature
* Divide one by the other to get heat loss
* Rabbit whole of trying to display calculated value rather than relying on calculator
* Used [config-template-card](https://github.com/iantrich/config-template-card)
* Allows you to template the options of child cards using JavaScript
* Provide list of dependent entities. Any changes evaluate the templates and recreate the child card.
* Supports `energy-date-selection` card as a special case. Can access start/end date and add a dependency on the current date selection.
* New heat loss explorer dashboard
* Specify date range you're interested in
* Can optionally specify start time and end time if you don't want to look at whole days
* Backend for statistics card is accessible via a web socket call to backend, easy to grab changes in heat generated and temp delta over time period
* Also throw in occupancy and solar gain
* Use a markdown card to present the retrieved data and calculated average heat loss, compared with average predicted heat loss over the same period
* Also show statistics graph of key temperatures and open energy monitoring graph over same time period
* Annoyingly statistics graph doesn't let you provide explicit start and end time, just an option to connect to `energy-date-selection`. Can't narrow graph to match start and end times.
