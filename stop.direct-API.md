# stop.direct API

# Stops by lon/lat

Searches for the stops to the given coordinates.

Endpoint:

* `https://stop.direct/stops?lon={lon}&lat={lat}&includeAgencyIds={includeAgencyIds}&excludeAgencyIds={excludeAgencyIds}&maxDistance={maxDistance}&maxCount={maxCount}`.  
Ex. https://stop.direct/stops?lon=8.6789481&lat=50.2272327&includeAgencyIds=db,rmv&maxDistance=3000&maxCount=3

Parameters:
* `lon` - longitude.
* `lat` - latitude.
* `includeAgencyIds` - agency ids (comma-separated) to include, for instance `db`, `rmv`, `vbb` etc. All agencies are included by default.
* `excludeAgencyIds` - agency ids (comma-separated) to exclude, for instance `db`, `rmv`, `vbb` etc. Applied after `includeAgencyIds`. None agencies are excluded by default.
* `maxDistance` - maximum distance in meters. Default is `10000`.
* `maxCount` - maximum number of stops per provided. Default is `5`.

Result:

```json
[
   {
      "agency":{
         "agency_id":"db",
         "agency_departure_board_url_template":"https://iris.noncd.db.de/wbt/js/index.html?typ=cd&bhf={stop_id}"
      },
      "stopResults":[
         {
            "stop":{
               "stop_id":"8005544",
               "stop_name":"Seulberg",
               "stop_lon":8.646005,
               "stop_lat":50.241906
            },
            "distance":2863.506393556657
         }
      ]
   },
   {
      "agency":{
         "agency_id":"rmv",
         "agency_departure_board_url_template":"https://www.rmv.de/auskunft/bin/jp/stboard.exe/dn?start=1&L=vs_html5&boardType=dep&maxJourneys=10&input={stop_id}"
      },
      "stopResults":[
         {
            "stop":{
               "stop_id":"3031284",
               "stop_name":"Bad Homburg v.d.H.-Ober-Erlenbach Oleanderweg",
               "stop_lon":8.678204,
               "stop_lat":50.227776
            },
            "distance":80.50095167218957
         },
         {
            "stop":{
               "stop_id":"3002431",
               "stop_name":"Bad Homburg v.d.H.-Ober-Erlenbach Erlenbach-Halle",
               "stop_lon":8.679265,
               "stop_lat":50.226203
            },
            "distance":116.82904827464249
         },
         {
            "stop":{
               "stop_id":"3031297",
               "stop_name":"Bad Homburg v.d.H.-Ober-Erlenbach Spessartstraße",
               "stop_lon":8.676613,
               "stop_lat":50.225241
            },
            "distance":277.4055513028632
         }
      ]
   }
]
```

`distance` is distance in meters between the input coordinates and the coordinates of the stop.