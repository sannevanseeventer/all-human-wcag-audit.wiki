<h2> Lighthouse score </h2>
<br>
<br>

<img width="654" alt="Schermafbeelding 2022-10-24 om 10 40 18" src="https://user-images.githubusercontent.com/112857444/197487212-164c7892-e010-41e0-ba73-88a608db9ac9.png">

<br>
<br>

<h2> Problemen, betekenis en oplossingen </h2>
Uit de Lighthouse test is een percentage van 86% uitgekomen. Dat betekent dat de ING website op accessibility nog niet heel goed scoort, terwijl je dat wel zou verwachten van een bankieren website. Hieronder documenteer ik de problemen die naar voren zijn gekomen, wat de problemen precies in houden en hoe het eventueel op te lossen is.  
<br>
<br>

<h3>Names and Labels</h3>
<img width="291" alt="Schermafbeelding 2022-10-24 om 12 06 38" src="https://user-images.githubusercontent.com/112857444/197502493-ad622d7a-b5a0-4c72-a3e9-6c9981f59976.png">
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
<img width="243" alt="Schermafbeelding 2022-10-24 om 12 08 27" src="https://user-images.githubusercontent.com/112857444/197502777-53ed94e2-82b1-4517-a948-18a1ba0fdfc9.png">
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
1. Background and foreground colors do not have a sufficient contrast ratio.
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



