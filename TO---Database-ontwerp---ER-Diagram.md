## ER Diagram
![](https://puu.sh/BKnMJ.png)

## Relevante onderdelen per product use case
**Note:**
Wanneer naar “Alle velden van Tabel X” wordt gerefereerd, dan zijn Nullable velden optioneel. 
***
Klant Aanmaken: 
* Alle velden van Klant (Tabel)
* Alle velden van Contactpersoon (Tabel)
***
Klantgegevens opzoeken:
* Klant →  klantnr (Veld)
* Klant →  naam (Veld)
***
Klantgegevens wijzigen:
* Alle velden van Klant (Tabel)
***
Contactpersoongegevens wijzigen:
* Alle velden van Contactpersoon (Tabel)
***
Inspectie inplannen:
* Alle velden van Inspectie (Tabel)
* Evenement → plaats, adres, naam (Veld)
* Klant → naam (Veld)
***
Inspectie annuleren:
* Alle velden van inspectie
* Inspectie moet wel bestaan in de database om dit mogelijk te maken
***
Inspectie zoeken:
* Inspectie → inspectienr (Veld)

**of**
* Evenement → naam (Veld)
* Inspectie → datum (Veld)
***
Inspecteur wijzigen:
* Alle velden van Inspectie (Tabel)
***
Inspecteur toevoegen:
* Alle velden van Inspectie (Tabel)
***
Beschikbaarheid inspecteurs controleren:
* Uit de “Beschikbaarheid” tabel de datums nagaan van een inspecteur wanneer het mogelijk is.
***
Vragenlijst opstellen:
* Alle velden van Vraag (Tabel)
* Alle velden van Vragenlijst (Tabel)
* Inspectie moet al gecreëerd zijn om de vragenlijst erbij op te kunnen stellen.
***
Vragenlijst ophalen:
* Vragenlijst → vragenlijstnr (Veld)

**of**
* Vragenlijst → inspectienr (Veld)
***
Vragenlijst wijzigen:
* Alle velden van Vragenlijst (Tabel)
***
Vragenlijst invullen:
* Alle velden van Vraag (Tabel)
    * Die heeft een vragenlijst nummer waar het kan refereren naar de juiste vragenlijst.
***
Rapportage verwerken:
* Alle velden van Rapportage (Tabel)
***
Bedrijfsdata compileren: 
* InspectieID's van (datum) t/m (datum) in inspecteurInspectieLijst (Tabel) 
* InspectieID's met status "geannulleerd" van (datum) t/m (datum) in InspecteurInspectieLijst + Inspectie + Status (Tabellen)
* Klant aanmaakdatum van (datum) t/m (datum)
* InspecteurID's in InspecteurInspectieLijst (Tabel)

* Aantal ingezette inspecteurs
* Aantal niet-ingezette inspecteurs
* Verschil tussen meest- en minst-ingezette inspecteur
* Aantal wijzigingen gesuggereerd in relatie tot aantal vragen per inspectie
* Aantal gewijzigde vragenlijsten
* Aantal afgelegde kilometers van inspecteurs
***
Plan opstellen:
* (Offertes via inspectie), Voorkeuren