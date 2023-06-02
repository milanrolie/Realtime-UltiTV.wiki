# Analyseren

## Opdracht
[kopie opdracht]

## User story

## Defintion of done

## Aanpak
Tijdens de analysefase heb ik samen met mijn groepje gekeken wat wij deze sprint voor de opdrachtgever konden implementeren in ons dashboard. Wij hebben gekeken naar verschillende real-time functionaliteiten. Ook hebben wij gekeken naar het project board om te kijken welke van de onderdelen wij konden combineren deze sprint. 

Samen hebben wij een huppelepupboard gemaakt om snel op ideen te komen. Uiteindelijk hebben wij het idee bedacht om een real-time goal event in het dashboard te implementeren. Het idee hierachter was dat degene die commentaar geeft altijd een update heeft van het laatst gebeurde spelelement met daarbij belangrijke data voor het geven van commentaar. 

# Ontwerpen

## Het idee
Omdat de huistijl die wij hebben gehanteerd al erg duidelijk was, en alles verwerkt is in een livingstyleguide was het heelmakkelijk om de implementatie van de functie door te voeren in ons project. Ik heb een schets gemaakt van de functie om duidelijkheid te krijgen binnen ons groepje. 

## Schetsen
Bij het schetsenwilde ik vooral bekijken hoe de commentator het best de data kon lezen binnen de functie. Hierbij  heb ik gekeken naar iconen, kleur en visuele hierarchie. 

Vervolgens heb ik gegeken naar een aantal subtiele animaties waarbij het idee was om de gebruiker mee te nemen in de data die te zien is op hetscherm. Door onderdelen van rechts naar links te laten vliegen ziet de gebruiker dat er een gebeurtenis is geweest.

## Het ontwerp
Het ontwerp van de functie is hieronder te zien.
afbeelding ontwerp

### Empty state
De functie is weg gewerkt tot er iets gebeurd. Daarvoor is de functie in de empty state (hieronder te zien). Hier is er nog geen data ingevoerd dus wordt er nog niet weergegeven.

### Loading state

### Ideal state
In de ideal state is alle data zichtbaar. Het blok is de volledige grote en je kunt door alle content scrollen. Het is hierbij voor de 

# Bouwen

## HTML & JavaScript 

## CSS 
De CSS van dit onderdeel was vrij simpel. Het toevoegen van een bepaalde functie op het moment dat er al een duidelijke huisstijl staat is erg makkelijk. Omdat wij een living styleguide en ontzettend veel variabelen hebben is het simpel om CSS toe te passen op HTML. Door de juiste classes te geven aan onderdelen wordt de CSS al op de juiste manier toegepast. 

Een uitdaging was dat de data die ingevoerd werd op de website nog niet bestaat op het moment dat er nog niets is ingevuld. Hierbij komt dus kijken dat de er data binnenkomt die ook gestyled moet worden. Ik heb geprobeerd deze data met animaties in te laten komen op het moment dat de data wordt ingevuld. Dit is helaas nog niet gelukt, wel zou dit een leuke uitdaging zijn voor de volgende UltiTV sprint.



## Greensock
De functie die wij hebben toegevoegd maakt gebruik van animaties. Deze heb ik gerealiseerd met de GSAP Library. Hiermee heb ik soepele animaties gebruikt die aangeroepen kunnen worden door een functie in JS. Ik heb het op deze manier gedaan zodat de animaties makkelijk gelinkt kunnen worden aan de nieuwe live data die binnenkomt in het dashboard. 

[code gsap]

## Data
Thomas is het data brein geweest dit project. Hij heeft het meeste ge

# Integreren
We hebben in één branch gewerkt. Omdat we meestal allemaal in een eigen partial werkte ging dit met weinig merge conflicten. GitHub zorgt er dus voor dat we onze code op één plek kunnen zetten. Doormiddel van Cyclic kunnen we de server omgeving runnen en een live versie van ons project publiceren.

# Testen

## User tests
Wij hebben user t

## Lighthouse

## Performance

# Oplevering bij de opdrachtgever

## Communicatie met de opdrachtgever.
In deze sprint heb ik contact gehad met de opdrachtgever. Ik heb met Tom gemaild over zijn beschikbare tijden en over het project waar wij aan het werken waren. Met Milan heb ik contact gehad om een moment in te plannen om de presentatie te houden. Ik vond het leuk dit te organiseren omdat ik het gevoel had dat ik erg betrokken was bij dit project en de opdrachtgever.

## Presenteren
De presentatie die wij hebben gegeven was een succes. Milan was erg tevreden over het werk wat wij hebben opgeleverd. Hij heeft gezegd dat qua design het ontzettend goed in elkaar zit en is enthousiast over de functionaliteiten die wij hebben toegevoegd. Hij heeft nog een aantal feedback punten gegeven die wij mee kunnen nemen naar de volgende sprint die wij voor UltiTV doen.

# Samenwerking
Tijdens deze sprint heb ik met mijn groepje een goede samenwerking gehad. Wij hebben alles duidelijk met elkaar gecommuniceerd en het plan wat wij hadden neergezet ook nageleefd. Ik denk dat door de fijne samenwerking wij ver zijn gekomen in ons project.

Wij hebben aan de hand van het project board gewerkt. Het project board is een fijne tool om gestructureerd aan het werk te gaan. Hiermee hebben wij ook gelijk de taken verdeeld en gekeken wat er nog moest gebeuren. In het board hebben wij ook de term MOSCOW gebruikt. Hiermee hebben wij in een overview naar het project gekeken om te zien wat er haalbaar was voor deze sprint. Er zijn bepaalde onderdelen die je ook terug ziet in de testfase waar wij als groepje nog niet aan toe zijn gekomen. Ook hebben wij verschillende leuke ideeën gehad om het project beter te maken maar helaas hebben wij deze functies ook naar voren moeten schuiven vanwege de tijd die wij hadden voor het project.

[project board]
