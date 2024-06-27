# Game spelen
## Inleiding
T-Stax is een mulitplayer platformer game met als hoofdmechanic het oppakken van objecten en elkaar. Het doel is om bij elk level naar het einde te komen door middel van parkour en puzzels. Samenwerking is hierbij belangrijk dus kies vrienden waar je op kan bouwen (letterlijk)!

## Installeren / executen
Voor het installeren / executen hebben we een documentatie online staan op: https://remcohoger.itch.io/t-stax

## Menu
Bij het opstarten van het spel kom je op de home screen beland met meerdere Knoppen.

Tutorial: Hier wordt je in een singleplayer tutorial level gestopt. Alle mogelijkheden qua controls worden hier laten zien om een idee te geven hoe je het spel kan spelen.

Settings: Hier kan je het volume veranderen van zowel de master, muziek als de sound effects.

Quit: Hiermee wordt het spel afgesloten.

Host: Hier wordt je als de host van een spel gezet, je wordt in het lobby level geplaats waar andere spelers via jou IP kunnen joinen. Als je met minimaal 2 spelers ben kan je de lift op om een level te kiezen.

Join: Naast de join knop zit een typveld waar je de IP van de host in kan vullen. Nadat je het hebt ingevuld en op join klikt wordt je automatisch verbonden met de host en naar zijn lobby als nieuwe speler gestuurd.

# Code
## Tech Stack
De game is gemaakt in GoDot, een game engine die makkelijk te leren is voor nieuwe gebruikers. Hierbij hebben we gebruik gemaakt van de codetaal van GoDot zelf, GD-script. De reden dat we deze taal hebben gekozen boven een bekendere taal die voor games wordt gebruik zoals C# is dat het voor dit project een groenere keuze was. De taal is speciaal voor GoDot gemaakt en de integratie van de taal naar de engine is dus zeer efficiënt. Daarnaast de is GD-script gemaakt om een lichtgewicht te zijn, wat betekent dat hij minder gebruik maakt van systeembronnen. Daarnaast lijkt de taal veel op python en is hij gemakkelijk op te pakken voor mensen die de taal nog niet kennen.

## State machine
-- To be contintued

# Testing
## Unit Tests
We used GUT (Godot Unit Testing) for our unit testing. GUT is a powerful testing framework designed specifically for the Godot Engine. It allows for easy creation and execution of unit tests, ensuring that our game's codebase remains reliable and maintainable. We choose GUT since it is recommended by Godot. However we found that GUT does not allow, or does not make it easy, to do integration tests. Which is why choose to have an open beta where we let the community test our game and provide them with the means to report any bugs they might have found. 


