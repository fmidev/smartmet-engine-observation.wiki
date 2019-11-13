This guide assumes a working SmartMet Server with observations already in use, and is for adding new stations only. This is not a guide for the initial configuration of observation engine.

## Configuration File

Locate the settings file for observation engine. You can see it's location from SmartMet Server's main configuration file in the block `engines`

```
engines:
{
	observation:
	{
		disabled        = false;
		configfile      = "engines/observation.conf";
	};
```

In the example the observation.conf file is in `engines`-directory realative to the main configuration file.


## Station types

Weather stations can be grouped by their qualities or by whatever is necessary.

Directive `stationtypes` is an array that contains the names of station groups.

```
stationtypes:
[
        "road",
        "foreign",
        "mareograph",
        "buoy",
        "airquality"
];
```

Example has five different station types defined. These names alone are not enough for the configuration to work.

## Meta Data for Station Types

The `metadata` directive can contain additional information and/or limits to describe station types.

```
meta_data:
{
    bbox:
    {
        road    = "-11.0,49.0,34.0,74.0,EPSG:4326";
        default = "18.0,59.0,33.0,70.0,EPSG:4326";
    };
    timestep:
    {
        flash = 1;
        default = 10;
    };
    first_observation:
    {
        road = "20190325090000";
        default = "190001010000";
    };
};
```

Example has defined the area where the stations are located with bounding box coordinates with `bbox` for station type `road`, and a default value for others.

Defined `timestep` for station type named `flash`, and a default value.

The first available point in time for station types observations with `first_observation`. 