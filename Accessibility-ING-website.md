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
<h2>Additional items to manually check</h2>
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


