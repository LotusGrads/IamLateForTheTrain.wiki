How I think we can get the information we need from PTV API.

1. Select train station
 - User inputs the train station name into a search bar
 - Use /v3/search to determine stop_id

2. Select train line and departure time
 - Using the same GET request from above, can determine available routes
 - Use /v3/departures/route_type/{route_type}/stop/{stop_id}/route/{route_id} to generate list of departure times for a selected stop_id
 - Group by route_id (can get name using /v3/routes), then group by direction (can get direction using /v3/directions/route/{route_id}), then order by time

3. Notifications
 - Obtain selected train station name, route+direction and scheduled time
 - Needs to use google api to determine ETAs…

--------
/v3/routes
route_id is associated with route_type. route_id: 1 = route_name: “Alamein”

/v3/search
-Can use this to generate a list of routes(train lines) based on an inputted train station origin
-Also contains route_id of the routes.
-Also contains stop_id. stop_id is associated with stop_name. stop_id: 1071 = stop_name: “Flinders Street Station”

/v3/directions/route/{route_id}
-Use this to determine direction name based on a direction_id. Eg. direction_id: 13 = direction_name: “Sunbury”

/v3/departures/route_type/{route_type}/stop/{stop_id}/route/{route_id}
-Generate list of departure times