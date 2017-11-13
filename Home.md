## Findings:
- Up to March 19'th, id's were switched more than once per day, making the sensors difficult to trace
https://github.com/Geodan/r_canbus/blob/ad87359cb521a1bddc718407fe4be56449b532dc/scripts/analysis.R#L16

- 

## Actielijst:

### Datakwaliteit
[Tom] Wat triggert een locatie-update?
  - 
[Joep] Hoe werken de ruitenwissen waarnemingen?

[Tom] Auto's terugvinden obv. vaste locaties (nacht)
	68641 waarnemingen hebben vin 'undefined' (1 voertuig?)

Ontbrekende data (indien mogelijk per auto, gebaseerd op metingen binnen 1 dag):
* 	[Joep] - remmen 1x aan = 1x rem los
* 	[Joep] - alarmlicht 1x aan = 1x uit
* 	[??] - ruitenwissers => uitzoeken hoe dat werkt
* 	[??] -  snelheid: ~5kph intervallen
* 	[Tom] - air temp => uitzoeken wat interval is
* 	[Joep] - fog lights => 1x aan = 1x uit

[Joep] Check: afstand geom ~ snelheid * tijd er tussen

[??] Populatie van voertuiggedrag (snelheid, remmen)

[Joep] Rem-aan, aanvullen met: 
	start-snelheid, eind snelheid, tijdsinterval, A (versnelling)



### Inzichten:
Waarnemingen per weekdag (weekend slechte dekking)
