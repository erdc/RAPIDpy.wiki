##Getting USGS Daily Gage Data
You can use this to download USGS daily avg flow data. BE CAREFUL because overuse will get you blocked from downloading data.

Example reach_id_gage_id_file:
```
COMID, USGS_GAGE_ID
2000, 503944
...
```

Example:
```python
from os.path import join
main = "/home/username/data"
rapid_manager.generate_usgs_avg_daily_flows_opt(reach_id_gage_id_file=join(main,"mississippi_usgsgage_id_comid.csv"),
												start_datetime=datetime.datetime(2000,1,1),
												end_datetime=datetime.datetime(2014,12,31),
												out_streamflow_file=join(main,"streamflow_2000_2014.csv"), 
												out_stream_id_file=join(main,"streamid_2000_2014.csv"))
```