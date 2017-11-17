## Findings:
- Up to March 19'th, id's were switched more than once per day, making the sensors difficult to trace
https://github.com/Geodan/r_canbus/blob/ad87359cb521a1bddc718407fe4be56449b532dc/scripts/analysis.R#L16

- A braking event is characterised by brake start signal followed by brake off signal (1 -> 0). After a brake off, no additional brake off is expected. Taking into account all braking signals from 2017-04-01, 96% of the sequences consists of 1-0 or 0-1. The remaining 4% is 0-0 or 1-1, indicating one or several missing measurements. 

- Linear distance between measurements compares reasonably well with travelling distance calculated from speed recordings and time. Deviations are large when (1) vehicle is not moving for a long period of time; (2) distance between measuremens is very large. The case where the vehicle is not moving can be fixed in methodology. 

## Dataquality
[Tom] What triggers a location update
  
[Joep] How do the wiper signals work

[Tom] Is it possible to connect vehicles to specific origin locations (night)
	- There are 68641 measurements with a vin of 'undefined' (could be 1 sensor)

How much of the data is missing (if possible per vehicle, based on measurements per day):
* 	[Joep] - bakes 1x on = 1x brakes off
* 	[Joep] - alarmlicht 1x on = 1x off
* 	[??] - wipers => find out how this works
* 	[??] -  speed: ~5kph intervals
* 	[Tom] - air temp => find out what the interval is
* 	[Joep] - fog lights => 1x on = 1x off

[??] Can we find populations in vehicle behaviour? (combine avg speed, brake usage etc.)

[Joep] Brake-on, add information: 
	start-speed, end-speed, timeinterval, A (acelleration)

[Joep] Kleinste reminterval is 1 seconden. Dus:
	- geen metingen onder 1 seconde OF alles afgerond naar 1 seconde

[Joep] dt/dv diagram filteren/kleuren op startsnelheid

[?] Estimate percentage of time that data is missing, e.g. no measurements for minutes while last recorded speed was > 0 km/h.

## Data insights

Koppelen Canbus NDW
	Zoeken op punten langs A2 binnen 12 meter van OSM rijbaan
	Analyse op rij/rem gedrag
	Koppelen obv. gedeelde OSM rijlijn met NDW lusdata

## Done

[Joep] Uitrekenen hoeveel % remwaarnemingen ontbreekt
