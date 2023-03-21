## Overview

Many new optional fields can be inserted in the Mod.json where airline name and feet composition are defined. Each new field is optional and explained below. Adding these fields will not impact players who do not have ACEOTweaks installed.

Many of the new fields are arrays. Each entry in the array applies to an aircraft in the corresponding position in the fleet array. Entering only a single value in the array will automatically apply that value to all aircraft in the fleet.

---

## Implemented Fields

* `"shortName": "name"` Will be used in some GUI elements to replace `name`. Does not need to be unique.  
> `"name": "My Airline (Historic Liveries, Red Background)",`  
> `"shortName": "My Airline"`

* `"tweaksFleet":[]` If populated, will overwrite `"fleet":[]` when tweaks is installed.  
> `"fleet":["B737800"],`  
> `"tweaksFleet":["B737800",:B737900:]`  

**`"fleet"` _must always contain at least one valid value, otherwise the airline will be hidden_**  
_For airlines which only use new aircraft, it is reccommended to specify this/these in the original `"fleet"` section, and specify the aircraft pack as a dependency in the workshop_

* `"tweaksFleetCount":[]` Overwrites `"fleetCount"` when teaks is installed. Future features will expect this to be a count of aircraft, not a ratio.  
> `"fleetCount":[1],`  
> `"tweaksFleetCount":[17,4]`  

* `"arrayHomeCountryCodes":[]` Like countryCode but can accept multiple. Adds to countryCode if defined.

* `"arrayForbiddenCountryCodes":[]` Extends the "nationality" system by forbidding any flights to or from the listed countries. Does not check player airport's country, as doing so would entirely eliminate flights from this airline.

* `"remainWithinHomeCodes": true`  If true, airline cannot operate routes which have any endpoint outside of the Home Country(s) (either from `"countryCode"` or `"arrayHomeCountryCodes"`)

* `"cargo": true` If true, airline only operates cargo service. Will automatically attempt to convert PAX aircraft to cargo configs by removing night windows, ect.

---

## Planned Features

_WIP_