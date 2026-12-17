---
title: >
  Home Assistant: EEBUS integration with Vaillant Heat Pump
tags: home-assistant heat-pump
---

wise words

* Rely heavily on myVaillant API integration to manage heat pump from Home Assistant. Sensor readings are infrequently updated (every 5 minutes in worst case), needs internet connectivity to Vaillant's cloud servers, doesn't give full access to all heat pump data.
* EEBUS is an standard that allows heat pumps and other devices to exchange energy data and coordinate with home energy management system
* Vaillant heat pumps with the Vaillant internet gateway support the EEBUS protocol
* Diagram showing heat pump, controller, gateway, home assistant and vaillant cloud with communication protocols between
* Most unrestricted access by tapping into ebus. Can wire in an ebus adapter that forwards ebus traffic to Home Assistant
* Needs extra hardware and will in theory void your Vaillant warranty once connected
* EEBus could be an interesting half way house if it provides same access as myVaillant over local network with lower latency and more frequent update
* There are multiple integrations for Home Assistant which allow it to operate as an EEBUS home energy management system
* Decided to use the [eebus-ha-bridge](https://github.com/volschin/eebus-ha-bridge) integration
* Specifically designed to work with heat pumps, and Vaillant in particular
* Exposes sensibly named and typed entities in Home Assistant
* Multiple contributors and a decent history of releases

# Installation

* Documentation is in German but browser translated the page well enough for me
* Simplest if you have a dedicated Home Assistant device, running on Home Assistant OS, like my Home Assistant Green. Check the documentation for other scenarios.
* Project consists of both a Home Assistant Marketplace (formerly HACS) integration and an Addon
* You have to install the same GitHub repo *twice*, once as an integration and once as an addon. 
* The instructions assume you wilL install integration, install and start addon, then finally configure the integration
* When I tried it, Marketplace immediately launches the integration configuration wizard after installation. It won't work until you have the addon running. Open another instance of the Home Assistant client, install and run the addon, then come back to complete the wizard.
* First screen asked for host and port to use when connecting to the Addon. Use "localhost" and the default port number.
* Next screen asks for the "SKI" identifier for the device you're connecting to
* The instructions assume that the EEBus device you're integrating with is available and running when you start the Addon. You're asked to look in the Addon logs to find the SKI identifier for the device.
* Vaillant EEBus support is off by default. Use the myVaillant app to enable it before installing anything in home assistant
* Start app -> Hamburger Menu -> Network Settings -> EEBUS
* I didn't do this so didn't know what to enter. Fortunately, you can also get the SKI from the Vaillant app in EEBUS -> Gateway Info.
* While you're in the EEBUS section of the app, you should see Home Assistant appear in the list of available devices. Select it and hit the Trust button. This gives Home Assistant permission to talk to the gateway.
* Copy the SKI identifier into the Home Assistant config wizard and submit
* It should find the device, confirm that it's a Vaillant Arotherm and create a corresponding Home Assistant device and entities
* Disk space up 400MB after install, most of which is the docker container for the Addon
* Negligible CPU and memory usage while running

# Features

* Was hoping to use EEBus as a local replacement for the myVaillant API
* Have sensors that update more frequently than myVaillant's ridiculous five minute interval
* End up with something more robust that doesn't depend on Internet connectivity and Vaillant's cloud servers
* You get climate and water heater entities that cover the core functionality in the Vaillant app
* Hot Water Boost
* Indoor and Outdoor temperature sensors
* Power consumption
* Generic status and diagnostic sensors
* Doesn't cover complete set of myVaillant Features
  * No schedules
  * No HVAC
  * No absence mode
  * No heat curve or minimum flow temperature
* EEBus protocol includes flow and return temperatures but Vaillant doesn't support that feature
* Energy Management Features
  * Power limiting
  * Power flexibility

# Latency

* Architecture is push based, falling back to 5 minute polling if stream broken
* State changes (Heating on/off/auto) seem to be pushed immediately
  * Turn on heating using myVaillant, typically 10-30s latency before EEBUS entity updates
  * Change to min flow temperature in myVaillant takes 5-10s before target flow temperature in Vaillant live monitor updates
* Continuous values like power and temperature are pushed at most once a minute
* Power rounded to nearest watt, room temperature and outdoor temperature rounded to nearest 0.5C, rather than the 0.1C in myVaillant
* Hot water temperature rounded to nearest 1C rather than 0.5C in myVaillant
* There also seems to be some additional throttling of temperature updates. Not seeing every transition during DHW run. Typically every 4-6 minutes or so.
* Seems like Vaillant have gone out of their way to make it slightly worse than myVaillant in every way
* Most I might use sensors for is as a fallback for dashboard display if myVaillant is temporarily unavailable
* Does give me local access for hot water boost and turning heating on and off
* Gives completely local implementation of shower dashboard
* Not sure it makes sense to use local heating on/off when heat curve and min flow temp settings need to be made using myVaillant. If there's a myVaillant outage, don't want heating turned on with wrong settings.
* Looks like ebus is the only way to go for proper local control

# Power Limiting

* Limit power consumption to below specified number of watts
* Heat pump will reduce compressor modulation until below limit
* If still too high at minimum modulation will turn off
* At minimum modulation heat pump draws 450-650W
* At first glance setting limit at 650W will force close to minimum modulation
* Lots of complicating factors
* Initial compressor ramp is hardwired, compressor may be block on startup if power limit hit in first two minutes
* DHW runs need full power
* Defrosts need more power
* My only way of changing power limit is via Home Assistant. Worried about getting stuck if Home Assistant device breaks at bad time
* Does have a failsafe feature. Can be configured to ignore power limit if heartbeat with bridge addon is interrupted 

# myVaillant API Issues

* Occasional outages where API is completely unavailable
* Longer lasting periods, often after an outage, where data queried from API is out of date
* During these periods changes made in app or Home Assistant are applied immediately then old data returned when you query
* Home Assistant updates values of entities by polling every couple of minutes and a few seconds after any change
* Looking at activity can see change made and then apparently reverted back a few seconds later. Change has been applied, current value of entity is wrong.
* Behavior is consistent with updates from Vaillant gateway to cloud being queued at server when under heavy load and then applied in order
* See changes applied, just delayed.
* I've seen delays of a few minutes to over an hour

# Resilience

* During outage manage as best as we can. Can use EEBus to turn off heating if getting way too hot, or turn on if way too cold. Nothing beyond that without access to heating curve and min setpoint
* When outage over get state back to where it should be and handle any missed transitions (turn heating on or off as required)
* Don't rely on current entity values in automation logic if you can avoid it.
* Switch to EEBus for cases where no significant decline in experience - e.g. hot water management
* Use EEBus as fallback when myVaillant unavailable or falling behind
* For temperatures create composite template that uses EEBus if myVaillant unavailable or more than 0.5C different.
* Add special case sensor for current temperature below, on or above target. Replace hardcoded 17s everywhere in code.
* Use EEBus climate entity to turn heating on/off and check status
* Add helpers that record last heating curve and min setpoint value successfully set and use those for display
* Need to take care when setting value where current value is out of date and same as value trying to set. Home Assistant will ignore what it sees as redundant set. Can use python script to set state in HA to last value set before setting new value. 
* Wrap whole thing in a script rather than repeating everywhere