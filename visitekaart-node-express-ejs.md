# Analyseren 🔎
Deze sprint leren we over Data-driven-web. Het doel van deze sprint was ons visitekaartje uit sprint 1 nu server-side te maken in plaats van statisch in het begin. ik heb eerst mijn gegevens ingevuld in whois ik moest het paar x doen omdat ik mijn api niet zag in de docs.

# Installeren 🔗
Ik ben terug gegaan naar mijn oude visitekaartje en heb eigenlijk alle bestanden die ik nodig heb (css, images etc.) toegevoegd aan het nieuwe connect-your-tribe-profile-card project. Ik heb de css en de images toegevoegd aan de /public map binnen het project.

Ik zag ook dat de head, body en de footer verdeeld zijn in verschillende bestanden, niet meer in 1 bestand. Ik heb alle code wat in de head hoort, in de head.ejs gezet. Het visitekaartje van mij zelf heb ik in de index.ejs gezet en de body main en html afgesloten in de footer.ejs 


# Bouwen ⚙️
```node
import express from 'express'

const url = 'https://whois.fdnd.nl/api/v1/member/zenit-araya'
const data = await fetch(url).then((response) => response.json())
```
Met dit stukje code wordt mijn data ge-fetched van de server. De await zorgt ervoor dat eerst alles wordt ingeladen, en dan pas alle data wordt opgehaald.
```node
const data = await fetch(url).then((response) => response.json())

```
Wat hier gebeurt, is dat de data moet worden gerendered in de index.ejs


```node 
app.get("/", function (req, res) {
    res.render("index", data);
});
```

# ontwerpen📝

Ik wou heel graag een nieuwe design maken voor deze opdracht omdat officieel de visitekaart niet van mijn is ik heb de code niet zelf gemaakt in sprint 1 omdat ik toen nog niks wist van code en begreep er ook niks van. ik kreeg in deze sprint niet genoeg tijd om iets nieuws te maken omdat node, express en ejs compleet nieuw voor mij is en het nog niet goed begreep.
ik heb ook voor deze sprint niet ontworpen of geschetst.

# Integreren 🖊️

Ik heb eerst de leertaak gevorkt en daarna een website link (pagina) aangemaakt op Cyclic.

>https://sparkling-attire-tick.cyclic.app/
<img width="440" alt="Schermafbeelding 2023-04-05 om 11 14 16" src="https://user-images.githubusercontent.com/112856019/230037142-68b1f790-28ff-4f0a-8a72-691158ac46b0.png">

# Terminal 👩🏾‍💻
Ik gebruik de terminal om te kijken of alles goed gaat wat ik codeer. Npm Install - Npm Start

<img width="584" alt="Schermafbeelding 2023-04-05 om 11 13 35" src="https://user-images.githubusercontent.com/112856019/230037040-7dc8e43c-78ba-41fd-993e-7279afe1368e.png">
