# Analyseren

## Opdracht
Je maakt in deze leertaak een real-time applicatie waarmee mensen direct met elkaar in verbinding staan om te chatten, berichten te sturen, vragen te stellen, een chatbot te gebruiken, of iets anders.

## User story
_Een commentator wil door middel van een melding zien door wie er een punt gemaakt is wanneer de score wordt ingevoerd._

## Definition of done
<img width="830" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/9b49af94-57fd-4c3c-8ebc-4694d679236b">


## Aanpak
Tijdens de analysefase heb ik samen met mijn groepje gekeken wat wij deze sprint voor de opdrachtgever konden implementeren in ons dashboard. Wij hebben gekeken naar verschillende real-time functionaliteiten. Ook hebben wij gekeken naar het project board om te kijken welke van de onderdelen wij konden combineren deze sprint. 

Samen hebben wij een huppelepupboard gemaakt om snel op ideen te komen. Uiteindelijk hebben wij het idee bedacht om een real-time goal event in het dashboard te implementeren. Het idee hierachter was dat degene die commentaar geeft altijd een update heeft van het laatst gebeurde spelelement met daarbij belangrijke data voor het geven van commentaar. 

# Ontwerpen

## Het idee
Omdat de huistijl die wij hebben gehanteerd al erg duidelijk was, en alles verwerkt is in een livingstyleguide was het heelmakkelijk om de implementatie van de functie door te voeren in ons project. Ik heb een schets gemaakt van de functie om duidelijkheid te krijgen binnen ons groepje. 

## Schetsen
Bij het schetsenwilde ik vooral bekijken hoe de commentator het best de data kon lezen binnen de functie. Hierbij  heb ik gekeken naar iconen, kleur en visuele hierarchie. 

Vervolgens heb ik gegeken naar een aantal subtiele animaties waarbij het idee was om de gebruiker mee te nemen in de data die te zien is op hetscherm. Door onderdelen van rechts naar links te laten vliegen ziet de gebruiker dat er een gebeurtenis is geweest.

<img width="1003" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/b4bc82cf-54ec-4721-8355-416ca0292139">

## Het ontwerp
<img width="1438" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/972cfd01-1d3b-46a4-8264-0cdb924f3144">

Het ontwerp van de functie is hieronder te zien. <br>
<img width="321" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/54dac0a8-1c00-406b-a28b-8d5b0f6cf378">

<img width="994" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/39261e80-66cc-48de-bb5b-6ca47c6afb13">

### Empty state
De functie is weg gewerkt tot er iets gebeurd. Daarvoor is de functie in de empty state (hieronder te zien). Hier is er nog geen data ingevoerd dus wordt er nog niet weergegeven.

<img width="303" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/c278a4e7-5209-47ad-9571-66917e254b73">

### Loading state

<img width="459" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/2b243ff2-5e6f-4751-8aa4-3e1519e69f78">

### Ideal state
In de ideal state is alle data zichtbaar. Het blok is de volledige grote en je kunt door alle content scrollen. Het is hierbij voor de 

<img width="351" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/bb81cca8-3c1b-4e3c-a7a6-ebb1aacbeaab">


# Bouwen

## HTML & JavaScript 

```
// Socket.IO logic
io.on("connection", (socket) => {
  console.log("User connected");

  // Send the score history to the newly connected client
  socket.emit("scoreHistory", scoreHistory);

  // Listen for the player score event
  socket.on("playerScore", (score) => {
    console.log("Player score data:", score); // Log the data being sent

    // Add the score to the score history array
    scoreHistory.push(score);

    // Emit the player score to all connected clients
    io.emit("scoreUpdate", score);
  });

  // Disconnect event
  socket.on("disconnect", () => {
    console.log("User disconnected");
  });
});
```

```
function submitForm(event) {
  event.preventDefault();

  const teamScored = document.getElementById("teamScored").value;
  const playerScore = document.getElementById("playerScored").value;
  const playerAssist = document.getElementById("playerAssist").value;
  const playerPasses = document.getElementById("playerPasses").value;

  socket.emit("playerScore", { team: teamScored, score: playerScore, assist: playerAssist, passes: playerPasses });

  document.getElementById("teamScored").value = "";
  document.getElementById("playerScored").value = "";
  document.getElementById("playerAssist").value = "";
  document.getElementById("playerPasses").value = "";
}
```

Hier is te zien hoe de data in de server wordt ontvangen doormiddel van een socket connectie.


## CSS 
De CSS van dit onderdeel was vrij simpel. Het toevoegen van een bepaalde functie op het moment dat er al een duidelijke huisstijl staat is erg makkelijk. Omdat wij een living styleguide en ontzettend veel variabelen hebben is het simpel om CSS toe te passen op HTML. Door de juiste classes te geven aan onderdelen wordt de CSS al op de juiste manier toegepast. 

Een uitdaging was dat de data die ingevoerd werd op de website nog niet bestaat op het moment dat er nog niets is ingevuld. Hierbij komt dus kijken dat de er data binnenkomt die ook gestyled moet worden. Ik heb geprobeerd deze data met animaties in te laten komen op het moment dat de data wordt ingevuld. Dit is helaas nog niet gelukt, wel zou dit een leuke uitdaging zijn voor de volgende UltiTV sprint.

``` css
 /* Spacing */
    --innerSpacing: .5rem;
    --outerSpacing: 1rem;

    /* Colors */
    --c-white: #FEFEFE;
    --c-whiteColumns: #FEFEFE;
    --c-lightGray: #f7f7f7;
    --c-hoverGray: #f8f8f8;
    --c-mediumGray: #eaeaea;
    --c-darkGray: #afb0af;
    --c-red: #D16950;
    --c-blue: #6f82ed;
    --c-green: #83CB69;
    --c-yellow: #F0C737;
    --c-dark: #252525;

    --c-borderColor: rgba(149, 157, 165, 0.2);

    /* Fonts */
    --primaryFont: 'Outfit', sans-serif;
    --secondairFont: 'Chakra Petch', sans-serif;
}
```

Hier is een voorbeeld te zien van de variabelen die er zijn toegevoegd. 

## Greensock
De functie die wij hebben toegevoegd maakt gebruik van animaties. Deze heb ik gerealiseerd met de GSAP Library. Hiermee heb ik soepele animaties gebruikt die aangeroepen kunnen worden door een functie in JS. Ik heb het op deze manier gedaan zodat de animaties makkelijk gelinkt kunnen worden aan de nieuwe live data die binnenkomt in het dashboard. 

``` javascript
if (content = true) {

gsap.from('.goal-scored', {
    x: "700%",
    delay: .2,
    duration: .7,
    ease: "circ.out"
})

gsap.from('.goal-time', {
    x: "300%",
    delay: .7,
    duration: .8,
    ease: "circ.out"
})
```

# Integreren
We hebben in één branch gewerkt. Omdat we meestal allemaal in een eigen partial werkte ging dit met weinig merge conflicten. GitHub zorgt er dus voor dat we onze code op één plek kunnen zetten. Doormiddel van Cyclic kunnen we de server omgeving runnen en een live versie van ons project publiceren.

# Testen
## Lighthouse
Coming soon..
## Performance
Coming soon..

# Oplevering bij de opdrachtgever

## Communicatie met de opdrachtgever.
In deze sprint heb ik contact gehad met de opdrachtgever. Ik heb met Tom gemaild over zijn beschikbare tijden en over het project waar wij aan het werken waren. Met Milan heb ik contact gehad om een moment in te plannen om de presentatie te houden. Ik vond het leuk dit te organiseren omdat ik het gevoel had dat ik erg betrokken was bij dit project en de opdrachtgever.

## Presenteren
De presentatie die wij hebben gegeven was een succes. Milan was erg tevreden over het werk wat wij hebben opgeleverd. Hij heeft gezegd dat qua design het ontzettend goed in elkaar zit en is enthousiast over de functionaliteiten die wij hebben toegevoegd. Hij heeft nog een aantal feedback punten gegeven die wij mee kunnen nemen naar de volgende sprint die wij voor UltiTV doen.

<img width="913" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/d931d54e-7848-4e50-a395-b55afafffd74">
<img width="915" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/380aeddb-01a7-4810-8640-cfe547ff0a1d">
<br>
Ik sta er zelf helaas niet bij omdat ik de foto heb gemaakt.. :)
<br>

<img width="432" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/aad143eb-c622-483a-9946-bb448b822725">



# Samenwerking
Tijdens deze sprint heb ik met mijn groepje een goede samenwerking gehad. Wij hebben alles duidelijk met elkaar gecommuniceerd en het plan wat wij hadden neergezet ook nageleefd. Ik denk dat door de fijne samenwerking wij ver zijn gekomen in ons project.

Wij hebben aan de hand van het project board gewerkt. Het project board is een fijne tool om gestructureerd aan het werk te gaan. Hiermee hebben wij ook gelijk de taken verdeeld en gekeken wat er nog moest gebeuren. In het board hebben wij ook de term MOSCOW gebruikt. Hiermee hebben wij in een overview naar het project gekeken om te zien wat er haalbaar was voor deze sprint. Er zijn bepaalde onderdelen die je ook terug ziet in de testfase waar wij als groepje nog niet aan toe zijn gekomen. Ook hebben wij verschillende leuke ideeën gehad om het project beter te maken maar helaas hebben wij deze functies ook naar voren moeten schuiven vanwege de tijd die wij hadden voor het project.

[project board]

Ook heb ik met mijn groepje veel kennis gedeeld. Wij hebben ons best gedaan om de elkaar alles te laten begrijpen en de code aan elkaar uitgelegd. 

<img width="595" alt="image" src="https://github.com/milanrolie/Realtime-UltiTV/assets/112857190/99941fe6-b71e-444c-aebc-51881ad84216">

