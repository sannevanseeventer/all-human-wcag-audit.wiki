<h2> Lighthouse score </h2>
<br>
<br>

<img width="654" alt="Schermafbeelding 2022-10-24 om 10 40 18" src="https://user-images.githubusercontent.com/112857444/197487212-164c7892-e010-41e0-ba73-88a608db9ac9.png">

<br>
<br>

<h2> Problemen, betekenis en oplossingen </h2>
Uit de Lighthouse test is een percentage van 86% gekomen. Dat betekent dat de ING website op accessibility nog niet heel goed scoort, terwijl je dat wel zou verwachten van een bankieren website. Hieronder documenteer ik de problemen die naar voren zijn gekomen, wat de problemen precies in houden en hoe het eventueel op te lossen is.  
<br>
<br>

<h3>Namen en labels</h3>
<i>1. Image elements do not have [alt] attributes</i>
<br>
<br>
<b>Betekenis:</b> Afbeeldingen op de ING site hebben geen alt attribuut. Alt is ervoor bedoeld om zoveel mogelijk informatie te geven aan mensen  die slechtziend zijn of zelfs blind en bijvoorbeeld een screenreader gebruiken. Alt tekst moet het doel en de betekenis duidelijk omschrijven.
<br>
<br>
<b>Oplossing:</b> Een eenvoudige oplossing voor dit probleem is om alt toe te voegen aan je html, zie voorbeeld:
-- nog even nagaan hoe je code erin krijg: img src="img.jpg" alt="Vrouw op telefoon"
<br>
<br>
<br>
<i>2.Links do not have a discernible name</i>
<br>
<br>
<b>Betekenis:</b> De links hebben geen herkenbare namen en kunnen zo niet begrepen worden of voorgelezen worden door screen readers. 
<br>
<br>
<b>Oplossing:</b> Zorg ervoor dat alle link tekst zichtbaar en toegankelijk is voor screen readers. Gebruik aria-label, zie voorbeeld:
-- code??  a href="help.html" aria-label="Opties om hulp te krijgen">Krijg hulp
<br>
<br>

<h3>Contrast</h3>
<i>1. Background and foreground colors do not have a sufficient contrast ratio.</i>
<br>
<br>
<b>Betekenis:</b> Het contrast tussen de achtergrond en de tekst is niet voldoende. Laag contrast tekst is erg moeilijk en soms onmogelijk te lezen voor sommige gebruikers. 
<br>
<br>
<b>Oplossing:</b> Zorg ervoor dat het contrast tussen de achtergrond en de voorgrond (tekst) groot is en goed te lezen. zie voorbeeld: 
'''css background-color: #000;
color: #FFF;
<br>
<br>
<br>
<h3>Navigatie</h3>
<i>1. Heading elements are not in a sequentially-descending order.</i>
<br>
<br>
<b>Betekenis:</b> De titels staan niet in de juiste semantische volgorde. Dat is voor een screen reader lastig te begrijpen.  
<br>
<br>
<b>Oplossing:</b> Zorg dat alle koppen zijn gemarkeerd met h1 tot en met h6 en dat deze in de goede volgorde staan. Het niveau na een h1-element moet bijvoorbeeld een h2-element zijn en geen h3-element.
<br>
<br>
<br>
<h2>Handmatige test/Keyboard</h2>
<br>
<br>
<i>1. The page has a logical tab order</i>
<br>
<br>
<b>Betekenis:</b> Sommige gebruikers gebruiken het toetsenbord om door een site te gaan. Hierbij is het bijvoorbeeld handig om een duidelijke outline te hebben om de links waar je op dat moment bent. 
<br>
<br>
<b>Verbeteringen:</b> De ING website gebruikt twee kleuren outline. Dit is verwarrend. Het beste is om één kleur te gebruiken. Ook is de tabvolgorde niet heel erg logisch. In de navigatie worden bijvoorbeeld de eerste menu-items overgeslagen. 
<br>
<br>
<br>
<i>2. Interactive controls are keyboard focusable</i>
<br>
<br>
<b>Betekenis:</b> Alle interactieve elementen zijn met de tabs te bereiken.
<br>
<br>
<b>Verbeteringen:</b> Alle interactieve elementen op de ING website zijn te bereiken, zoals knoppen en links. De volgorde is alleen niet logisch en verwarrend. Je kan dit oplossen met een tabindex in de code. 
<br>
<br>
<br>
<i>4. Interactive elements indicate their purpose and state</i>
<br>
<br>
<b>Betekenis:</b> Alle interactieve elementen moeten hun status aangeven en te onderscheiden zijn van niet-interactieve elementen.
<br>
<br>
<b>Verbeteringen:</b> Bij de ING website is dit soms wel en soms niet het geval. Bij de zoekbalk zie je bijvoorbeeld geen gekleurde rand eromheen en is het niet duidelijk dat je bij het zoekveld staat. 
<br>
<br>
<br>
<i>5. The user's focus is directed to new content added to the page</i>
<br>
<br>
<b>Betekenis:</b> De gebruiker wordt gelijk naar de nieuwste content op de pagina geleidt. 
<br>
<br>
<b>Verbeteringen:</b> Bij de ING website is dit niet het geval. Je moet eerst door andere elementen komen om bij de nieuwste content te komen. je kan dit oplossen met een tabindex van -1. 
<br>
<br>
<br>
<i>6. User focus is not accidentally trapped in a region</i>
<br>
<br>
<b>Betekenis:</b> De gebruiker kan alle pagina's bereiken, vooruit en achteruit. 
<br>
<br>
<b>Verbeteringen:</b> Bij de ING website is dit niet het geval. Er worden 2 elementen in het menu overgeslagen. 
<br>
<br>
<br>
<i>7. Custom controls have associated labels</i>
<br>
<br>
<b>Betekenis:</b> Aangepaste elementen hebben bijpassende labels.
<br>
<br>
<b>Verbeteringen:</b> Bij de ING website is soms niet het geval. Je kan dit oplossen door aria-label toe te voegen aan de html.   
<br>
<br>
<br>
<i>7. Custom controls have ARIA roles</i>
<br>
<br>
<b>Betekenis:</b> Zorg ervoor dat alle klikbare elementen een rol en aria-kenmerk hebben. 
<br>
<br>
<b>Verbeteringen:</b>  De ING heeft dit goed gedaan en alle Aria attributen hebben een bijpassende rol.  
<br>
<br>
<br>
<i>8. Visual order on the page follows DOM order</i>
<br>
<br>
<b>Betekenis:</b> De volgorde volgt de DOM volgorde (Document Object Model). Dit houdt in dat de pagina een logische boomstructuur heeft. Elke tak van de boom eindigt in een knooppunt en elk knooppunt heeft weer andere elementen. 
<br>
<br>
<b>Verbeteringen:</b>  De ING heeft dit ook goed gedaan, alleen de knoppen in het dropdown menu zijn niet zichtbaar te bereiken. 
<br>
<br>
<i>9. Offscreen content is hidden from assistive technology</i>
<br>
<br>
<b>Betekenis:</b> Informatie wat niet op de pagina staat maar wel aanwezig is in bijvoorbeeld een drop-down menu is veborgen.
<br>
<br>
<b>Verbeteringen:</b>  De ING heeft dit goed gedaan en de informatie die verborgen moet zijn is verborgen en wordt niet opgenoemd. 
<br>
<br>
<i>10. HTML5 landmark elements are used to improve navigation</i>
<br>
<br>
<b>Betekenis:</b> HTML5-elementen zoals main, nav en side fungeren als oriëntatiepunt op de pagina waarnaar schermlezers en andere ondersteunende technologieën kunnen springen. 
<br>
<br>
<b>Verbeteringen:</b>  De ING heeft dit goed gedaan. Met de keyboard functie ga je netjes van boven naar onder. Beginnend bij de nav, main en footer. 
<br>
<br>
<br>
<h2>Screenreader test</h2>



