**Product Use Case Diagram**

![](https://puu.sh/BDwSd.jpg)

\
**Product use case beschrijvingen**

BUC nr: 1\
PUC nr: 1\
PUC naam: Klant aanmaken\
Trigger: Klantgegevens\
Preconditie: Klant bestaat nog niet in het systeem\
Actor: Sales medewerker\
Stapsgewijze beschrijving (scenario):\
	1.1 De medewerker maakt een nieuwe klant aan in het systeem.\
	1.2 De medewerker voert de klantgegevens in.\
	1.3 De medewerker slaat de klant op.

Resultaat:\
	Een nieuwe klant is aangemaakt in het systeem

BUC nr: 1\
PUC nr: 2\
PUC naam: Plan opstellen\
Trigger: Klant-, locatie- en datumgegevens\
Preconditie:\
Actor: Sales medewerker\
Stapsgewijze beschrijving (scenario):\
	2.1 De medewerker maakt een nieuwe inspectie aan in het systeem.\
	2.2 De medewerker voert de gegevens in die met de klant bepaald zijn.\
	2.3 De medewerker geeft voorkeuren van de klant in verband met de vragenlijst aan.\
	2.4 De medewerker slaat de nieuwe inspectie op.\
	2.5 Het systeem maakt een offerte aan aan de hand van de inspectie.\
	2.6 De medewerker stuurt de offerte op naar de klant.

Resultaat:\
Inspectie bestaat in het systeem en wacht op bevestiging van de klant

BUC nr: 2\
PUC nr: 3\
PUC naam: Klantgegevens opzoeken\
Trigger: Klantnummer\
Preconditie: Klant bestaat in het systeem\
Actor: (Sales- of operationele medewerker)\
Stapsgewijze beschrijving (scenario):\
	3.1 Medewerker voert (klantnummer of naam) in.\
	3.2 Systeem zoekt klant op.

Resultaat:\
	Klantgegevens zijn beschikbaar


BUC nr: 2 \
PUC nr: 4\
PUC naam: Vragenlijst opstellen\
Trigger: Offerte, Inspectiegegevens\
Preconditie: Klant heeft bevestigd met de inspectie door te willen gaan\
Actor: Sales- en operationele medewerker\
Stapsgewijze beschrijving (scenario):\
4.1 De medewerkers halen de opmerkingen en voorkeuren van de klant uit het systeem.\
4.2 De medewerkers stellen vast wat de inspectie moet inhouden buiten de wensen van de klant.\
4.3 De medewerkers stellen een vragenlijst op.\
4.4 De medewerkers slaan de vragenlijst op.\
4.5 Het systeem stelt de vragenlijst beschikbaar voor inspecteurs.\
\
Resultaat:\
	De vragenlijst is beschikbaar\
\
BUC nr: 2\
PUC nr: 5\
PUC naam: Beschikbaarheid inspecteur controleren\
Trigger: Aanvraag voor inspectie\
Preconditie: Er zijn inspecteurs in het bedrijf\
Actor: Sales- of operationele medewerker\
Stapsgewijze beschrijving (scenario):\
	5.1 De medewerker vraagt de lijst op van inspecteurs.\
	5.2 Het product weergeeft alle inspecteurs van het bedrijf.\
	5.3 De medewerker vraagt om de beschikbaarheid te tonen van de inspecteurs.

Resultaat:\
Een lijst van beschikbare tijden/datums op het scherm zichtbaar van inspecteurs

BUC nr: 2\
PUC nr: 6\
PUC naam: Inspectie inplannen \
Trigger:  Inspectiegegevens\
Precondities: Inspectie is bevestigd, één of meerdere inspecteurs beschikbaar\
Actor: Sales- of operationele medewerker\
Stapsgewijze beschrijving (scenario): \
6.1 De medewerker voert gegevens in van de inspectie.\
6.2 De medewerker zoekt beschikbare inspecteur.\
6.3 De medewerker plant inspecteur in.\
\
Resultaat:\
Inspectie is gepland\
\
BUC nr: 2\
PUC nr: 7\
PUC naam: Vragenlijst ophalen\
Trigger: Klantnummer\
Preconditie: Vragenlijst is aanwezig\
Actor: Inspecteur\
Stapsgewijze beschrijving (scenario):\
7.1 De inspecteur logt in met zijn accountgegevens.\
7.2 De inspecteur krijgt de lijst van vragenlijsten en festivallocaties te zien. \
7.3 De inspecteur kiest de vragenlijst uit die ingevuld moet worden.

Resultaat:\
De vragenlijst is te zien

BUC nr: 2\
PUC nr: 8\
PUC naam: Vragenlijst wijzigen\
Trigger: Wijziging voor vragenlijst\
Preconditie: Vragenlijst bestaat\
Actor: Sales- of operationele medewerker\
Stapsgewijze beschrijving (scenario):\
8.1 De medewerker opent de vragenlijst.\
8.2 De medewerker bewerkt de vragenlijst.\
8.3 De medewerker bevestigt de vragenlijst.\
\
Resultaat:\
Vragenlijst is gewijzigd\
\
BUC nr: 2\
PUC nr: 9\
PUC naam: Vragenlijst invullen\
Trigger: Vragenlijst / antwoorden\
Precondities: Evenement is bezig, Inspecteur kan inloggen, Inspecteur is gepland voor dit evenement.\
Actor: Inspecteur\
Stapsgewijze beschrijving (scenario):\
9.1 De inspecteur logt in op de applicatie.\
9.2 De inspecteur selecteert het evenement.\
9.3 De inspecteur opent de vragenlijst.\
9.4 De inspecteur voert de antwoorden in.\
9.5 Het product slaat de antwoorden op.

Resultaat:\
Vragenlijst is ingevuld en opgeslagen

BUC nr: 2\
PUC nr: 10\
PUC naam: Rapportages verwerken\
Trigger: Ingevulde vragenlijst(en)\
Precondities: Vragenlijsten zijn correct ingevuld\
Actor: Operationeel medewerker\
Stapsgewijze beschrijving (scenario):\
10.1 De medewerker selecteert het ingevulde vragenlijst.\
10.2 De medewerker exporteert het resultaat naar excel.\
10.3 Het product verwerkt de gegevens voor de rapportage.

Resultaat:\
Rapportage is opgeslagen

BUC nr: 3 \
PUC nr: 11\
PUC naam: Sollicitant informeren\
Trigger: Goedgekeurde sollicitatie\
Preconditie: \
Actor:  Manager\
Stapsgewijze beschrijving (scenario):\
	11.1 De manager keurt de sollicitatie goed.\
	11.2 Het product stuurt een email naar de sollicitant.

Resultaat:\
Bevestiging is doorgegeven

BUC nr: 4\
PUC nr: 12\
PUC naam: Bedrijfsdata compileren\
Trigger: Kwartaal tijdstip is voorbij\
Preconditie: De data is niet corrupt\
Actor: Manager\
Stapsgewijze beschrijving (scenario):\
	12.1 De manager haalt de bedrijfsdata op.\
	12.2 De manager stelt het systeem in voor compilatie van data.\
	12.3 De manager start het systeem voor data compilatie. 

Resultaat:\
Het systeem heeft de bedrijfsdata is gecompileerd

BUC nr: 6\
PUC nr: 13\
PUC naam: Inspectie annuleren\
Trigger: Inspectie-informatie\
Preconditie: Inspecteur is toegewezen aan een inspectie\
Actor: Operationeel medewerker\
Stapsgewijze beschrijving (scenario):\
13.1 De medewerker opent de planning.\
13.2 De medewerker zoekt de relevante inspecteur op.\
13.3 De medewerker doet poging tot verwijderen.\
13.4 Het product vraagt om bevestiging.\
13.5 De medewerker bevestigt de verwijdering.\
13.6 Het systeem verwijdert de planning.\
13.7 Het systeem notificeert de inspecteur.
 
Resultaat:\
Verzoek tot inspectie is ingetrokken

PUC nr: 14\
PUC naam: Klantgegevens wijzigen\
Trigger: Nieuwe klantgegevens\
Preconditie: Informatie over de klant is veranderd of was incorrect ingevoerd\
Actor: Sales medewerker\
Stapsgewijze beschrijving (scenario):\
	14.1 Medewerker zoekt klantgegevens op.\
	14.2 Medewerker past gegevens aan waar nodig.\
	14.3 Medewerker slaat wijzigingen op.

Resultaat:\
	Het systeem bevat de gewijzigde gegevens over de klant

\
**Traceability matrix**

![](https://puu.sh/BDx7A.png)

**Requirements**

/
[![Image from Gyazo](https://i.gyazo.com/2d29a39fc745268b56ea7239c7018380.png)](https://gyazo.com/2d29a39fc745268b56ea7239c7018380)
/

**Navigatie model**

Voor het hoofd navigatiemodel is Hub & Spoke gekozen. Er moet altijd een mogelijkheid zijn om terug naar het hoofdscherm te kunnen waar alle opties beschikbaar zijn, en de meeste acties binnen het product staan los van elkaar. Binnen dit navigatiemodel wordt ook voor bepaalde stappen het stepwise-model geïmplementeerd voor een gestroomlijnd proces. Dit wordt ook binnen de wireframes aangegeven./

Hub & Spoke/

/

Stepwise/

/
/

Wireframes

Voor de verduidelijking zijn er schetsen gerealiseerd, deze zullen worden aangehouden bij het realiseren van de applicatie. //


Klant aanmaken of wijzigen/

/

