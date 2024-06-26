# Inleiding
# keuzes van implementatie
### Gebruik van TileMap voor Tegelbeheer

De TileMap node wordt gebruikt om tegels in het spel te plaatsen. Dit biedt een efficiënte manier om een spelwereld op te bouwen met een grid-based layout. Door TileMap te gebruiken, kunnen tiles eenvoudig worden geplaatst, gewist en bewerkt met behulp van gridcoördinaten. Deze keuze verhoogt de modulariteit van de editor en maakt het gemakkelijker om levels te ontwerpen en aan te passen.
### Optimalisatie met Voorbeeldweergave (preview)

Om de gebruikerservaring te verbeteren, wordt een voorbeeldweergave (preview) gebruikt bij het slepen en tekenen van tiles. Voordat een actie wordt voltooid, zoals het voltooien van een lijn of vierkant, wordt een tijdelijke voorbeeldweergave getoond van hoe de tiles eruit zouden zien als ze worden geplaatst. Dit minimaliseert het aantal ongedaanmakingen (undos) door gebruikers en maakt het mogelijk om visuele feedback te geven voordat tiles definitief worden geplaatst.
### Gebruik van Export Variabelen voor Aanpasbaarheid

Door belangrijke variabelen zoals cam_spd, max_zoom, min_zoom, enzovoort te markeren met export, zijn deze variabelen toegankelijk vanuit de Godot Inspector. Dit maakt het mogelijk om de editor aan te passen en af te stemmen op specifieke behoeften zonder dat er handmatige aanpassingen in de code nodig zijn. Het verhoogt ook de flexibiliteit bij het afstemmen van de editor op verschillende projecten en vereisten.
### Signaalgebruik voor Inter-Node Communicatie

Het gebruik van signalen, zoals move_editor_finished, biedt een gestructureerde manier om inter-node communicatie te ondersteunen binnen de scene tree. Signalen worden uitgezonden wanneer bepaalde gebeurtenissen plaatsvinden, waardoor andere nodes binnen het project kunnen reageren op die gebeurtenissen zonder directe koppelingen tussen nodes te vereisen. Dit bevordert de modulaire opbouw en onderhoud van de editor.
### Het opslaan in JSON files
In het Save en Load bestand is er bewust gekozen voor JSON files in plaats van directe scene-instanties, wat verschillende voordelen biedt voor de ontwikkeling en het beheer van levels. Door JSON te gebruiken kunnen gegevens op een gestructureerde wijze worden opgeslagen, los van de specifieke toestand van de scene op het moment van opslaan. Dit bevordert de georganiseerde gegevensstructurering en maakt het gemakkelijker om de gegevens te beheren en te onderhouden gedurende de ontwikkelingscyclus.

Het belangrijkste voordeel van het gebruik van JSON is de onafhankelijkheid van de scene-status tijdens het laden en opslaan van gegevens. In tegenstelling tot directe scene-instanties, waarbij de opgeslagen gegevens sterk afhankelijk zijn van de exacte configuratie en toestand van de scene, kunnen JSON-gegevens consistent worden geladen en opgeslagen zonder dat dit beïnvloed wordt door veranderingen in de scene tijdens de ontwikkeling.



# Bresenham's Line Algorithm

Bresenham's line algorithm is een raster-gebaseerd algoritme dat gebruikt wordt voor het tekenen van rechte lijnen tussen twee punten. Het belangrijkste voordeel van dit algoritme is de efficiëntie en de mogelijkheid om met geheel getallen te werken, wat zorgt voor snelle berekeningen en nauwkeurige plaatsing van pixels of tiles.
Hoe het Werkt

Het algoritme begint met de begin- en eindcoördinaten van de lijn en bepaalt vervolgens welke punten op de raster moeten worden gemarkeerd om de lijn te vormen. Het berekent de verschillen in de x- en y-coördinaten (dx en dy) en gebruikt deze waarden om te bepalen welke richting de lijn opgaat. Het algoritme volgt een beslissingsproces om te bepalen of de lijn meer horizontaal of verticaal beweegt, en markeert de juiste punten op het raster terwijl het deze beslissingen neemt.