## Overview

Many new optional fields can be inserted in the Mod.json where airline name and feet composition are defined. Each new field is optional and explained below. Adding these fields will not impact players who do not have ACEOTweaks installed.

Many of the new fields are arrays. Each entry in the array applies to an aircraft in the corresponding position in the fleet array. Entering only a single value in the array will automatically apply that value to all aircraft in the fleet.

---

## Implemented Fields

* `"shortName": "name"` Will be used in some GUI elements to replace `name`. Does not need to be unique.

> Example:  
> `"name": "My Airline (Historic Liveries, Red Background)",`  
> `"shortName": "My Airline"`

