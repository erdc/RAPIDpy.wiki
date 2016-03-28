##Inflow from Land Surface Models
Code to use to prepare input data for RAPID from Land Surface Models (LSM) such as ECMWF ERA Interim Data or NASA GLDAS/NLDAS/LIS data.

##Step 1: Create folders for RAPID input and output
In this instance:
```
$ cd $HOME
$ mkdir -p rapid-io/input rapid-io/output
```
##Step 2: Change the locations in the files
Here is an example script to use the code.
```python
from datetime import datetime
from RAPIDpy.inflow import run_lsm_rapid_process
#------------------------------------------------------------------------------
#main process
#------------------------------------------------------------------------------
if __name__ == "__main__":
    run_lsm_rapid_process(
        rapid_executable_location='/home/alan/autorapid/rapid/src/rapid',
        rapid_io_files_location='/home/alan/autorapid/rapid-io',
        lsm_data_location='/home/alan/autorapid/era_data', #path to folder with LSM data
        simulation_start_datetime=datetime(1980, 1, 1),
        simulation_end_datetime=datetime(2014, 12, 31),
        generate_return_periods_file=False,
    )
```

##Step 8: Add RAPID files to the work/rapid/input directory
Make sure the directory is in the format [watershed name]-[subbasin name]
with lowercase letters, numbers, and underscores only. No spaces!

Example:
```
$ ls /rapid-io/input
nfie_texas_gulf_region-huc_2_12
$ ls /rapid-io/input/nfie_texas_gulf_region-huc_2_12
comid_lat_lon_z.csv
k.csv
rapid_connect.csv
riv_bas_id.csv
weight_era_t511.csv
x.csv
```