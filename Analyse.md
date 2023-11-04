## Analysefase
Tijdens de analysefase heb ik gesproken met alle teamleden die werken voor de opdrachtgever Funda. Hieruit is gebleken dat we nog hard moeten werken en dat we concretere plannen moeten bedenken voor het vervolg.

## Feedback andere groepen
* Comments publiek of prive?

* Toegevoegde comments, hoe komt dat eruit te zien?

* Hoeveel lijsten max toevoegen?

* Design uniek, erg mooi!!

* Alle bewaarde huizen witruimte naar kijken

* Lijstblokken grootte naar kijken, is misschien te groot

* Fontgrootte minimaal 16px

## Oplossing feedback

De fontgrootte gaan we vergroten en de witruimte gaan we gelijk maken. Verder gaan we "fake" comments neerzetten om te laten zien hoe dat er uit gaat zien. Verder gaan we meerdere opties bekijken voor de vormgeving van de lijstblokken design;

Comments zijn openbaar voor de mensen waarmee de lijst is gedeeld;

De maximaal aantal lijsten zijn 6 lijsten per gebruiker

## Feedback vorige sprint review

[Feedback vorige sprint](https://github.com/SamaraFellaDina/the-client-website/wiki/Feedback-opdrachtgever)

In mijn vorige feedback sessie heb ik de ontvangen feedback zorgvuldig doorgenomen. Mijn voornemen is om de aangegeven issues te verwerken in de nieuwe code die ik ga ontwikkelen. In deze nieuwe fase richten we ons specifiek op het verbeteren van de toegankelijkheid van onze website, zodat deze voor iedereen gemakkelijk te gebruiken zal zijn.

## Doel van deze sprint: Accesibility
Toegankelijkheid op het web gaat over het maken van websites en apps die voor iedereen gemakkelijk te gebruiken zijn, ongeacht hun beperkingen of speciale behoeften. Dit is belangrijk omdat het ervoor zorgt dat iedereen toegang heeft tot informatie en diensten online, inclusief mensen met beperkingen zoals slechtziendheid, doofheid of motorische beperkingen. Toegankelijkheid maakt het web inclusief en zorgt ervoor dat niemand wordt buitengesloten. Het draagt bij aan een betere online ervaring voor iedereen.

Deze sprint staat toegankelijkheid centraal in onze opdracht voor Funda. Mijn doel was om dit belangrijke aspect toe te passen op ons project. Om te beginnen heb ik de huidige Funda-website geinspecteerd en een Lighthouse-test uitgevoerd om de toegankelijkheid van de site te beoordelen. Vervolgens heb ik dezelfde test toegepast op onze versie van de Funda favorieten pagina.

## Lighthouse test: huidige website
Ik heb een lighthouse test uitgevoerd op de website van Funda om hier de toegankelijkheid te checken. Wat opviel was dat de toegankelijkheid van Funda nogal verbeterd kan worden.

![image](https://github.com/Naddybs/all-human-accessible-website/assets/144009698/4891ef76-abb2-4199-b6b3-4e99e7ac9009)

Hier zijn een paar audits die aantoonden waarom dit het geval is:

* Attributen komen niet overeen met hun rollen

* Aanbeveling voor contrast

* Img elementen hebben alt attributen die overbodig zijn

## Lighthouse test: Versie 1 redesign

![image](https://github.com/Naddybs/all-human-accessible-website/assets/144009698/71edf985-b0fb-4246-9f06-5d2b30ce5f84)

De Lighthouse-test heeft enkele problemen geïdentificeerd met onze eerste versie van de website. Eerst en vooral, er was een probleem met de kleuren op de website. De kleuren die we gebruikten voor de achtergrond en tekst hadden niet genoeg contrast, wat betekent dat ze moeilijk te onderscheiden waren. Dit is een probleem voor mensen met slechtziendheid omdat ze moeite hebben om de tekst te lezen. Dit zagen we ook in de huidige funda website.

![image](https://github.com/Naddybs/all-human-accessible-website/assets/144009698/4bb32782-df0d-4818-af0c-1b52684e0b52)

Een ander probleem was dat de ALT-teksten niet goed te herkennen en focusbaar waren. Dit maakt het navigeren met een screenreader moeilijk, omdat de screenreader gebruikers niet begrijpen waar de links naartoe leiden.

Daarnaast waren de koppen niet in de juiste volgorde geplaatst. Het is belangrijk dat de koppen op een webpagina in de juiste volgorde staan, zodat mensen met behulp van screenreaders de structuur van de pagina begrijpen. Als de koppen de juiste volgorde missen, kan dit tot verwarring leiden.

Tot slot waren er kansen om de toegankelijkheid van de website te verbeteren met betrekking tot de toetsenbordnavigatie. Dit betekent dat mensen die de website met het toetsenbord bedienen, moeite hadden om efficiënt door de site te navigeren.

Om deze problemen aan te pakken in de nieuwe code, moeten we zorgen voor een beter kleurcontrast, duidelijke en unieke ALT-teksten, de juiste volgorde van koppen en verbeterde toetsenbordnavigatie. Deze aanpassingen zullen ervoor zorgen dat onze website veel toegankelijker is voor iedereen, inclusief mensen met beperkingen.

## conclusie:
De resultaten van deze tests dienden als een belangrijke aanleiding om mijn aanpak te veranderen. Het werd duidelijk dat er ruimte was voor verbetering en dat toegankelijkheid een centrale focus moest worden in ons werk. Daarom begon ik met het schrijven van nieuwe code, waarbij toegankelijkheid als uitgangspunt diende. We streven ernaar om een website te bouwen die voor iedereen gemakkelijk te gebruiken is, ongeacht eventuele beperkingen, en deze sprint markeert een belangrijke stap in die richting.

