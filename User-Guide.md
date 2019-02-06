# User Guide

## Classes
### `GcamLandclassSplit`
Provides the ability a GCAM landclass into multiple classes based on the fractional amount present in the observed data per subregion.  This method is more desirable than the default "even percentage" split that Demeter conducts.  The output file replaces the GCAM target landclass (e.g. RockIceDesert) with the user-selected classes (e.g. snow and sparse) per subregion.  The new file becomes what is referenced as the projected file in Demeter.
```
:param observed_file:           Full path with file name and extension of the observed data file to be used in the
                                    Demeter run.
:param projected_file:          Full path with file name and extension of the projected data file that has been
                                    extracted from a GCAM output database for use with Demeter.
:param target_landclass:        Name of the landclass from the projected file to split (e.g. RockIceDesert).
:param observed_landclasses:    List of landclass names from the observed data to substitute (e.g. ['snow', 'sparse'].
:param metric:                  Name of the subregion used. Either 'basin_id' or 'aez_id'.
:param out_file:                Full path with file name and extension for the altered projected data file.

:return:                        Data frame; optionally, save as file
```

### `GcamLandclassSplit` Methods
`process_basin` - process GCAM land allocation file configured for 32 Regions and 235 Basins.
`process_aez` - process GCAM land allocation file configured for 32 Regions and 18 AEZs.

### Usage:
```python
from extractor import GcamLandclassSplit

# instantiate the class
c = GcamLandclassSplit(observed_file=<your observed file>,
                       projected_file=<your GCAM land allocation file>,
                       target_landclass='RockIceDesert'
                       observed_landclasses=['snow', 'sparse'],
                       metric='basin_id',
                       out_file=<your outfile>)

# run this for a Region/Basin configured file; this will create a new output file
df = c.process_basin()
```