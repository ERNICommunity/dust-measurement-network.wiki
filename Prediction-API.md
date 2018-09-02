The dust level prediction API lives at `TBD`

It currently only exposes a single endpoint for predicting the dust levels for a specific hour.

### 1. POST /predict
Authorization: none

Request headers: none

Content-type: application/json

Body:

The body contains the features to predict from. These contain the expected weather conditions at the predicted hour and the weather and dust information from previous hours.

Example:
```
{
	"pressure": 1010,
	"humidity": 93, 
	"wind_speed": 2,
	"wind_deg": 150,
	"sensor_id": 570,
	"P1_minus_1": 34.30222222,
	"P2_minus_1": 15.95037037,
	"humidity_minus_1": 100,
	"pressure_minus_1": 100,
	"wind_deg_minus_1": 27,
	"wind_speed_minus_1": 1,
	"P1_minus_2": 22.53772,
	"P2_minus_2": 9.838478,
	"humidity_minus_2": 100,
	"pressure_minus_2": 1009,
	"wind_deg_minus_2": 0,
	"wind_speed_minus_2": 1,
	"P1_minus_3": 12.84533,
	"P2_minus_3": 6.149333,
	"humidity_minus_3": 100,
	"pressure_minus_3": 1010,
	"wind_deg_minus_3": 27,
	"wind_speed_minus_3": 2,
	"P1_minus_4": 12.24571,
	"P2_minus_4": 5.097143,
	"humidity_minus_4": 100,
	"pressure_minus_4": 100,
	"wind_deg_minus_4": 31,
	"wind_speed_minus_4": 2,
	"weekday": 4,
	"hour": 10
}
```

wind_deg*: wind direction in degrees

sensor_id: the ID of the sensor to predict for. Can be one of `[570, 627, 2009, 2868, 4577, 9872, 10403, 11584, 14320, 15169]`. These are the IDs of existing dust sensors located in Zurich (see luftdaten for details).

P1_minus_* + P2_minus_*: the previous pollution values

weekday: number of day in the week - zero-based, Monday = 0

hour: hour of the day - zero-based

### Important
Since the API requires values from previous observations to predict the future, predicting for longer periods ahead must be done hour by hour. Basically, at hour H we can predict for H+1, then feed that prediction back to predict for H+2 and so on.

We might eventually introduce a separate endpoint to automate this, it should not be too difficult.