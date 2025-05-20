Welkom bij de leerkrachtenhandleiding van Dwengo-1. Deze handleiding beschrijft alle mogelijke dingen die u kunt doen op de website als leerkracht.

**Doelpubliek**

Deze handleiding is bedoeld voor leerkrachten die graag meer zouden leren over hoe ze maximaal gebruik kunnen maken van de website.

# Klassen

Net zoals in het echt, bestaan er op de website klassen. Hieronder vind je een overzicht over hoe je klassen aanmaakt en beheert.

![image](https://github.com/user-attachments/assets/c0cb8703-3e7c-4086-aa59-98dc1c6824e7)

## Aanmaken

Om te beginnen moet je een naam ingeven voor de nieuwe klas.
![image](https://github.com/user-attachments/assets/7dcc4156-2bad-4f20-af5c-9a353852eb26)

Daarna druk je op de knop 'aanmaken'. Je zult een pop-up zien met de share-code van de klas. Deze kun je doorsturen naar leerlingen om ze de mogelijkheid te geven de klas toe te treden.
![image](https://github.com/user-attachments/assets/fde3f7ae-6873-46df-a186-27b78ecb4bd3)

Nu heb je een nieuwe klas aangemaakt. Als je drukt op de naam van de klas kun je die beheren. Hieronder wordt er daar dieper op ingegaan.
![image](https://github.com/user-attachments/assets/5d022403-2591-4841-889c-db96733dd01c)


## Beheren

#### Leerlingen toevoegen

Leerlingen kunnen de klas toetreden door naar hun eigen klasoverzichtspagina te gaan en de deelcode in te vullen (Zie handleiding voor studenten TODO LINK). Eens ze dat hebben gedaan kun je de leerling weigeren of accepteren. 
![image](https://github.com/user-attachments/assets/e92a6442-7b74-4c8c-8b78-20e17b6abe9a)
![image](https://github.com/user-attachments/assets/3d850ab8-ca5d-4e59-ae41-eafa0f9cbbf1)

#### Leerkrachten toevoegen

TODO: foto aanpassen naar nieuwe versie met gebruikersnaam
Om leerkrachten toe te voegen moet je hun gebruikersnaam hebben. Deze kunnen ze vinden door bovenaan op het profiel icoontje te drukken.
![image](https://github.com/user-attachments/assets/691544ca-f8c2-44df-aff8-4322db0bdba8)

Vul de gebruikersnaam in en druk op de knop 'uitnodigen'.
![image](https://github.com/user-attachments/assets/07ca7eb0-de58-4fe6-a310-7f097cd0e67c)

De uitgenodigde leerkracht kan de uitnodiging nu vinden in de overzichtspagina van zijn of haar klassen.
![image](https://github.com/user-attachments/assets/19c42102-412a-4c00-8f49-25c2d987a309)


# Opdrachten

Binnen een klas is het mogelijk om opdrachten aan te maken. Aan een opdracht hangt een leerpad vast. De leerlingen kunnen dan (in groep) alle onderdelen oplossen binnen het leerpad. 

### Aanmaken

Het aanmaken van een opdracht kan op twee manieren. Via de pagina van een leerpad of via het tabblad 'opdrachten'. Beide komen op hetzelfde neer.

We beginnen met te navigeren naar een leerpad. Daar vinden we onderaan links op de pagina een knop 'Als opdracht geven'. Als we hier op drukken komen we terecht op de pagina waar we verdere info over de opdracht kunnen ingeven. 

![image](https://github.com/user-attachments/assets/9561470e-3409-42ca-9341-2ffaf4d2a707)

Op deze pagina geven we een titel, klas, deadline en beschrijving in. Ook kunnen we op deze pagina de leerlingen in groepen plaatsen. Dan drukken we op de knop 'aanmaken'.

![image](https://github.com/user-attachments/assets/fad20bb2-f831-4505-8e4f-9f3b5fc27d01)
![image](https://github.com/user-attachments/assets/e9c8d85c-c1de-4d77-b5db-b1672df22331)

Zo komen we terecht over de overzichtspagina van de opdracht die we net hebben aangemaakt.

![image](https://github.com/user-attachments/assets/b390fd7b-786d-471d-b262-cd0a963e6e20)

### Beheren

Op de pagina van een opdracht kunnen we die beheren. We kunnen het leerpad bekijken, de opdracht verwijderen en kijken naar de vooruitgang van de groepen.

### Vooruitgang 

Door te drukken op op de knop 'leerpad' komen we terecht op de pagina van het leerpad. Daar kunnen we links ervoor kiezen om de voortgang van een bepaalde groep te bekijken. Zo kunnen we voor de leerobjecten waar een indiening mogelijk is die indiening bekijken.

# Leerpaden

Leerpaden zijn trajecten die bestaan uit leerobjecten. Een leerobject kan een stuk tekst zijn met al dan niet een vraag op het einde. De leerobjecten in een leerpad volgen vaak een logische volgorde of gedachtestroom. Van deze leerpaden kun je opdrachten maken.

## Zelf leerpaden aanmaken

De kracht van de website komt echt naar boven wanneer je zelf leerpaden leert aanmaken. Dit is echter enkel aangeraden is voor geavanceerde gebruikers. Daarmee wordt bedoeld: gebruikers die ietwat tech-savy zijn. Het is aangeraden om ervaring te hebben met bestanden zippen, JSON en markdown. Dit zijn allemaal zeer simpele dingen die je makkelijk zelf kunt leren online, de rest wordt hier uitgelegd. 

### Leerpaden en leerobjecten

Een leerpad kun je vergelijken met een uitdeelbundel. Een leerobject kun je dan weer zien als een hoofdstuk/pagina/vraag uit die bundel. Met andere woorden: een leerpad bestaat uit een lijst van leerobjecten. Deze leerobjecten kunnen gewoon volgen op mekaar, of je kunt er een ingewikkeldere structuur in steken. Bijvoorbeeld: als een leerling op een reflectievraag het foute antwoord geeft, kun je die naar het ene leerobject sturen met wat extra herhalingsvragen of bij een juist antwoord gewoon naar het volgende hoofdstuk. Ben je nu al niet meer mee? Geen zorgen, hieronder wordt op al dit dieper ingegaan.

### Leerobjecten 101

Zoals hierboven gezegd is een leerobject een pagina uit een leerpad. Hieronder zie je een lijst van leerobjecten uit een leerpad.

![image](https://github.com/user-attachments/assets/93aa8f57-fdec-4ec7-94c4-84fe8635365d)

Maar hoe ziet de structuur er nu uit voor een eigen leerpad? Wel, begin met een map aan te maken. Die mag eender welke naam hebben maar we raden aan om iets herkenbaar te kiezen. 

![image](https://github.com/user-attachments/assets/95f407b1-0575-4510-81a5-e0eb79e5f35f)

Het simpelste leerobject bestaat uit twee bestanden: `content.md` en `metadata.json`. Laat deze name je niet afschrikken, het is niet zo moeilijk als het lijkt. Maak deze bestanden aan in de map die je net hebt aangemaakt.

![image](https://github.com/user-attachments/assets/cbe5349c-553c-4913-ac62-9d4c8aa651c4)

#### content.md

Eerst gaan we het bestand content.md invullen. Open het bestand met een tekstbewerker (bijvoorbeeld notepad of vscode). Je kunt hierin schrijven wat je wilt in markdown formaat. Dat is een soort word-bestand waar je opmaak doet in de vorm van speciale karakters. 
Bijvoorbeeld:
- een \# voor een lijn maakt er een titel van
- woorden tussen \** worden **vet**
- foto's kun je invoegen door een foto in de map te plaatsen en er een referentie naar te maken (internet!)

Om meer hierover te weten te komen zoek bijvoorbeeld naar "markdown cheatsheet".

#### metadata.json

Het bestand metadata.json beschrijft hoe de website moet omgaan met het bestand content.md. Hieronder geven we een voorbeeld invulling. Er wordt verder ingegaan op elke 'property'. Vergeet niet: tekst moet tussen apostroffen " staan, getallen en booleans (true of false) niet.

```json
{
    "hruid": "u_leerpaden101_leerobject_1",
    "version": 1,
    "language": "nl",
    "title": "Het eerste leerobject horende bij het leerpad leerpaden101",
    "description": "Dit is een ander zelf aangemaakt leerobject voor testdoeleinden",
    "content_type": "text/markdown",
    "keywords": [
    	"fill", "in", "the", "keywords", "here"
    ],
    "target_ages": [10, 11, 12],
    "teacherExclusive": false,
    "skos_concepts": ["the", "concepts"],
    "educational_goals": [
    	{"source": "source", "id": "id"}
    ],
    "copyright": "Team 1 SELab2 2025",
    "license": "CC0",
    "difficulty": 3,
    "estimated_time": 10,
    "return_value": {
    	"callbackUrl": "",
    	"callbackSchema": ""
    },
    "available": true,
    "teacher_exclusive": false
}
```

- **hruid**: Dit is een unieke identifier voor je leerobject. Zorg ervoor dat geen enkel van je andere eigen leerobjecten deze naam heeft. Dit moet altijd beginnen met `u_` en mag enkel kleine letters, cijfers en underscores '_' bevatten.
- **version**: Het versienummer van je leerobject. Ik heb gelogen: je kunt wel leerobjecten met dezelfde naam `hruid` hebben, op voorwaarde dat ze een verschillend versienummer hebben. Zo kun je makkelijk onderscheiden tussen verschillende versies.
- **language**: De taal van je leerobject. Je kunt kiezen uit: 'nl', 'en', 'de' en 'fr' voor nederlands, engels, duits en frans.
- **title**: De titel van je leerobject.
- **description**: De beschrijving van je leerobject.
- **content_type**: Dit is het formaat van je andere bestand: `content.md`. In dit geval zal dat dus `text/markdown` zijn.
- **keywords**: Een lijst met sleutelwoorden die horen bij dit leerobject.
- **target_ages**: Een lijst met leeftijden waarvoor het leerobject bedoeld is.
- **teacherExclusive**: Geeft aan of het leerobject enkel bedoeld is voor de leerkracht. Een leerling kan deze dus niet zien. Deze property kan enkel de waarde true of false aannemen, zonder apostroffen ". 
- **teacher_exclusive**: Door rare shenanigans tijdens het ontwikkelen van de website hebben we twee keer dezelfde property. Deze heeft dezelfde betekenis als die hierboven.
- **skos_concepts**: De concepten die aangebracht worden in dit leerobject.
- **educational_goals**: Geen idee, zet hier maar gewoon een lege lijst [].
- **copyright**: De copyright licentie, als je die hebt. Als je er geen hebt vul dan maar gewoon je naam in.
- **license**: Geen idee eigenlijk.
- **difficulty**: De moeilijkheid van het leerobject, gaande van 1 tot 10.
- **estimated_time**: De geschatte tijd die nodig is om het leerobject af te werken, in minuten.
- **return_value**: Kopieer maar gewoon van het voorbeeld voor deze.
- **available**: Kan je dit leerobject gebruiken? Zet maar op true anders kun je het niet gebruiken in je eigen leerpad.

Voila! Met een beetje geluk heb je nu je eerste leerobject. 

#### Preview

Om een preview te krijgen van wat je net hebt gemaakt kun je naar de home-pagina gaan op de website en 'Eigen leerinhoud' selecteren.

![image](https://github.com/user-attachments/assets/155b8ab8-45c5-4c35-9837-a1c5c8980960)

Vooraleer je het leerobject kunt uploaden moeten we er eerst een zipbestand van maken. Het is aangeraden van even op te zoeken hoe dit moet als je dat niet weet. Klaar? Alright let's go. Druk op 'leerobject uploaden', selecteer het zipbestand dat je net hebt gemaakt en druk op uploaden.

![image](https://github.com/user-attachments/assets/6b957e62-c172-4e56-8c4b-94345e7e43eb)
![image](https://github.com/user-attachments/assets/41227011-461f-4b74-ae24-3cdf8f6d6024)

Je kunt nu een preview krijgen van je leerobject door links op het vinkje te klikken.

![image](https://github.com/user-attachments/assets/f60b7794-04ca-4656-9c9e-0f93a300e4cd)

Als alles goed is gegaan kun krijg je dan rechts een voorbeeld! 
