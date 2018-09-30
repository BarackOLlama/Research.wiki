## **Product Use Case Diagram**

![](https://puu.sh/BDwSd.jpg)


## **Product use case beschrijvingen**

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


## **Traceability matrix**

![](https://puu.sh/BDx7A.png)

## **Requirements**

![](https://puu.sh/BDz2U.jpg)

## **Navigatie model**

Voor het hoofd navigatiemodel is Hub & Spoke gekozen. Er moet altijd een mogelijkheid zijn om terug naar het hoofdscherm te kunnen waar alle opties beschikbaar zijn, en de meeste acties binnen het product staan los van elkaar. Binnen dit navigatiemodel wordt ook voor bepaalde stappen het stepwise-model geïmplementeerd voor een gestroomlijnd proces. Dit wordt ook binnen de wireframes aangegeven.\

**Hub & Spoke**\

![](https://puu.sh/BDz46.jpg)

**Stepwise**\

![](https://puu.sh/BDz4P.jpg)

## **Wireframes**

Voor de verduidelijking zijn er schetsen gerealiseerd, deze zullen worden aangehouden bij het realiseren van de applicatie. \


**Klant aanmaken of wijzigen**\

![](https://puu.sh/BDz6k.jpg)

**Vragenlijst invullen**\

![](https://puu.sh/BDz7h.jpg)

**Lijst met inspecties**\

![](https://puu.sh/BDz8F.jpg)

**Inspectie inplannen of aanpassen**\

![](http://puu.sh/BDza9.jpg)

**Vragenlijst opstellen of wijzigen**\

![](https://puu.sh/BDzgb.jpg)

**Klant zoeken**\

![](https://puu.sh/BDzhu.png)

**Rapportages verwerken**\

![](https://puu.sh/BDzj9.jpg)

## **Onderzoek**

In dit onderzoek worden een tiental softwarepakketten vergeleken met de functies voor het bijhouden van administratieve taken die overeenkomen met de belangen van Festispec.

De pakketten geven we eerst weer in een longlist onder een set van criteria. Bij het kiezen van de criteria proberen wij de grootste problemen van Festispec te tackelen en daarbij de belangen van Festispec mee te nemen. 

![](https://puu.sh/BDzmR.jpg)

Vervolgens zijn er de drie administratieve systemen bepaald die het meest overeenkomen met de belangen van de te ontwikkelen Festispec applicatie. De toelichting volgt daarna.

![](https://puu.sh/BDznI.jpg)

Alle drie de softwarepakketten kunnen de vragenlijst niet bijhouden, maar dekken wel een groot aantal criteria, waardoor ze alsnog heel bruikbaar kunnen zijn.
\
**1. Oracle:**
De software kan het klantregister bijhouden, rapporten aanmaken en daarbij roosters plannen met een uitbreiding. Daarnaast kan met dit systeem ook de BTW automatisch berekend worden. Een nadeel is dat het product wel prijzig is en dat er cursussen nodig zijn om het product efficiënt te gebruiken.

**2. Exact Online:**
Exact Online komt overeen met Oracle en is een aanrader, omdat het op zichzelf aan belangrijke behoeften van Festispec kan voldoen. Met een verdere uitbreiding heeft het ook een roosterplanner waardoor het werk wat meer gecentraliseerd is. Voor Exact Online zal personeel ook goed ingeleerd moeten worden om op weg te kunnen met de software. Wat Exact Online als voordeel heeft tegenover Oracle is dat het in prijs een stuk voordeliger is.

**3. Gekko:**
Bij dit product kan er eerst een trial genomen worden om zo in te schatten of het product past bij de wensen van het betreffende bedrijf. Andere voordelen die Gekko heeft tegenover Exact en Oracle is het overal toegang hebben tot de software en de goede toegankelijkheid die het biedt voor rollen die buiten het administratieve gedeelte vallen. Als nadeel heeft Gekko geen uitbreiding om roosters in te plannen.

**Alternatieve oplossing:**
Omdat alle gekozen administratieve systemen geen mogelijkheid hebben om de vragenlijst bij te houden is het optioneel om de gegevens in excel op te slaan. Dit zou ook als oplossing kunnen dienen voor het plannen van roosters.
\

**Conclusie:**
Uit dit onderzoek blijkt dat Exact Online de meeste behoeften van Festispec kan dekken wanneer de alternatieve oplossing toegepast wordt. In combinatie met Excel kan Exact Online de vragenlijst bijhouden, de klant register bijhouden, Rapportages aanmaken en de roosters plannen met een uitbreiding. 

Gekko zou aangeraden worden mits het een roosterplanner had, Excel zou dit probleem ook kunnen oplossen, maar het centraliseren van de taken is efficiënter. Oracle was een goed alternatief met als enige nadeel dat het meer kost dan Exact Online.
\

_De keuze voor elk criterium is als volgt:_

**Vragenlijst bijhouden: **
Een van de grote problemen dat Festispec heeft is dat de antwoorden op de vragenlijst handmatig overgenomen moeten worden wanneer het vanuit de inspecteurs wordt ontvangen. 

**Klantregister bijhouden:**
Het bijhouden van klanten is goed om te hebben zodat ook rapporten voor specifieke klanten gemaakt kunnen worden, deze zijn weer bruikbaar voor de wekelijkse meetings. Daarbij kunnen de contactgegevens van de klant makkelijk opgeslagen worden voor hergebruik bij nieuwe inspecties bij dezelfde klant.

**Rapportage aanmaken:**
Het maken van bedrijfsrapportages is essentieel om een duidelijk beeld te krijgen van hoe Festispec eraan toe is. Hiermee kan Festispec bepalen waar het aandachtspunt ligt en hoe zij zich verder moeten ontwikkelen.

**Rooster plannen:**
Om goed bij te houden welke inspecteurs beschikbaar zijn, moet er een duidelijk overzicht zijn waarbij er makkelijk gezien kan worden wie er op een bepaald moment ingepland kan worden.
Dit zal de workflow van Festispec ook verbeteren.

**Goede toegankelijkheid:**
Dit is niet essentieel maar kan handig zijn wanneer er bijvoorbeeld nieuw personeel wordt aangenomen, het kost niet veel tijd voor het personeel om te leren hoe de software voor de administratieve taken in elkaar zit. Ook iemand die het vak niet kent zou overweg moeten kunnen met de software.

**BTW berekening:**
Voor een kwartaaloverleg is het gunstig om in rapporten te weergeven hoeveel BTW Festispec moet betalen. Momenteel is dit niet essentieel omdat dit niet een van de hoofdproblemen bij Festispec is.

**Trial/Free:**
Bij het aanschaffen van sommige programma’s is er de mogelijkheid om een trial ervan te nemen en in sommige gevallen zijn deze zelfs gratis. Het grote voordeel hiervan is dat een bedrijf eerst kan zien of de software wel geschikt is in de praktijk.

**Overal toegang:**
Dit wil zeggen dat ook buiten kantoor gegevens toegankelijk zijn, bijvoorbeeld door mobiele versies van de software.

