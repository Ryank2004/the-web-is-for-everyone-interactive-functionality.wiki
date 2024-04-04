### Mobile first

Ik werk altijd mobile first. Dit doe ik door code te schrijven voor de mobiele website en daarna media queries toe te voegen voor de verdere breakpoints. Uit feedback van sprint 6 van De Voorhoede heb ik geleerd dat ik niet een lap code voor mobiel moet schrijven en daaronder een nieuwe lap code voor tablet en desktop. De gouden tip was dat ik per onderdeel van mijn website moest kijken wat de breakpoints zijn. Een ding kan op 500px al lelijk zijn terwijl de andere pas bij 700px lelijk word.
Dit zorgt ook voor veel minder scroll tijd, omdat je alles op één plek hebt.

Dit hebt ik als volgt geschreven:
```css


.lijst-item {
    display: none;
    margin-right: 1em;
    padding: .5em 1em;
    border-radius: .9em;
    font-weight: 500;
    font-size: 1em;
}

.lijst-button {
    display: none;
    font-weight: 500;
    font-size: 1.2em;
    color: var(--tekstAchtergrondKleur);
    border: 4px solid var(--tekstAchtergrondKleur);
    background-color: var(--secundaireAchtergrondKleur);
    padding: .4em 1em;
    border-radius: .9em;
    transition: background-color 0.3s ease-out, color 0.3s ease-out;
}


.lijst-button:hover{
    background-color: #1995AD;
    color: white;
}

@media screen and (min-width: 900px) {
    
    .lijst-item {
        display: block;
    }

    .lijst-button {
        display: inline-block;
    }
}


@media  screen and (min-width: 1140px) {
    
    .lijst-item {
        font-size: 1.2em;
        margin-right: 1.1em;
    }

    .lijst-button {
        font-size: 1.35em;
        padding: .5em 1.1em;
    }
}

@media  screen and (min-width: 1380px) {
    
    .lijst-item {
        font-size: 1.5em;
        margin-right: 1.2em;
    }

    .lijst-button {
        font-size: 1.5em;
        padding: .6em 1.2em;
    }
}
```

### Nieuw header design

Ik maak gebruik van SVG images voor mijn "golven". Deze maak ik op https://www.shapedivider.app/

```css

.header-wave {
    position: absolute;
    width: 100%;
    left: 0;
    overflow: hidden;
    line-height: 0;
}

.header-wave svg {
    position: relative;
    display: block;
    width: calc(140% + 1.3px);
    height: 145px;
    z-index: -1;
}

.header-wave .shape-fill {
    fill: var(--secundaireAchtergrondKleur);
}

```
### Feedback & Feedforward

**Feedback**

Als je over de buttons heen hoverd verandert de kleur, dit laat zien dat het iets doet. Deze styling komt bij elke button terug. Vervolgens ziet de gebruiker in de navigatiebalk waar hij zich bevindt. Op de homepagina is deze automatisch gekleurd, waneer de gebruiker op de initiatieven pagina klikt veranderd die van kleur en verdwijnt de kleur bij de homepagina. Dit was een pittig stukje JavaScript, die ik hieronder uitgebreid uitleg.

**Feedforward**

Als feedforward heb ik alleen nog maar cursor states gebruikt. Wanneer de gebruiker hovered over iets waar hij op kan klikken veranderd de cursor naar een pointer. Zo weet de gebruiker dat hij er op kan klikken.

### Javascript uitleg voor active states header

Ik maak gebruik van feedback in de header, zodat de gebruiker weet waar hij zich bevindt op de website. Dit was alleen een stuk ingewikkelder dan ik dacht, omdat ik wou dat wanneer de gebruiker op de homepagina zit dat die dan al actief is. Dit zorgt voor complexe JavaScript. Die leg ik hieronder nog even (voor mezelf) uit. Ik zou dit namelijk nog lang niet uit mijn hoofd kunnen vertalen.

``` javascript

document.addEventListener("DOMContentLoaded", () => {
  // Krijg de huidige path van de URL.
  const currentPath = window.location.pathname;

  // Loop door alle navigatielinks.
  document.querySelectorAll('.lijst-item').forEach(link => {
      // Krijg het pad van de href attribuut voor de link.
      const linkPath = link.getAttribute('href');

      // Verwijder de 'active-state' klasse van alle links eerst
      link.classList.remove('active-state');

      // Controleer of de link overeenkomt met de huidige pagina.
      // Verwijder eventuele leidende en volgende slashes voor een juiste vergelijking.
      if (currentPath.replace(/^\/|\/$/g, '') === linkPath.replace(/^\/|\/$/g, '')) {
          // Voeg de 'active-state' klasse toe aan de overeenkomende link.
          link.classList.add('active-state');
      }
  });
});

```






/.../g: Dit zijn de begin- en eindtekens van een reguliere expressie in JavaScript. Alles wat tussen deze slashes staat, maakt deel uit van het zoekpatroon. De g aan het einde is een 'vlag' die staat voor 'globaal', wat betekent dat de zoekopdracht alle overeenkomsten in de string moet vinden, niet alleen de eerste.

^: Dit is een speciaal teken in reguliere expressies dat 'begin van de string' betekent. Als dit teken aan het begin van een zoekpatroon staat, zal het systeem alleen zoeken naar overeenkomsten aan het begin van de te onderzoeken tekst.

$: Dit is het tegenovergestelde van ^: het staat voor 'einde van de string'. Als dit teken aan het einde van een zoekpatroon staat, zoekt het systeem alleen naar overeenkomsten aan het einde van de te onderzoeken tekst.

\/: Dit is de manier waarop een slash (/) in een reguliere expressie wordt geschreven. Normaal wordt de slash gebruikt om het begin en het einde van de reguliere expressie aan te duiden, dus als je een daadwerkelijke slash in het patroon wilt opnemen, moet je er een backslash (\) voor zetten. Dit heet 'escaping'. In normale tekst vertegenwoordigt de slash gewoon zichzelf, maar hier in een reguliere expressie moet je het schrijven als \/.

|: Dit teken staat voor 'OF' in reguliere expressies. Het betekent dat het patroon aan de linkerkant van het teken of het patroon aan de rechterkant van het teken kan overeenkomen.
Samengevoegd: /^\/|\/$/g

Dus als ik deze stukken samenbreng:

^\/ betekent: zoek naar een slash (/) aan het begin van de tekst.
\/$ betekent: zoek naar een slash (/) aan het einde van de tekst.
| betekent dat aan een van deze twee voorwaarden kan worden voldaan: de slash kan aan het begin zijn of aan het einde.

Deze hele uitdrukking wordt gebruikt in methodes zoals string.replace() om alle slashes aan het begin of het einde van een tekst (de string) te vinden en te verwijderen. Wanneer toegepast zoals in currentPath.replace(/^\/|\/$/g, ''), verwijdert het begin- en eindslashes uit de string die in currentPath is opgeslagen. Als currentPath bijvoorbeeld zou zijn /over-ons/, verandert het na de vervanging in over-ons.

De reden om dit te doen in webontwikkeling is meestal om URL-paden te normaliseren voor vergelijking of andere doeleinden, omdat sommige frameworks of situaties een leidende of volgende slash vereisen, terwijl andere dat niet doen. Dit zorgt ervoor dat, ongeacht hoe de paden zijn opgezet, ze op een consistente manier kunnen worden vergeleken.

### Progressive Enhancement

Als de gebruiker geen CSS of JavaScript aan heeft staan moet de website nog wel functioneren (core functionality). Pure HTML dus. Dit heb ik getest.

<img width="605" alt="Screenshot 2024-04-04 at 18 50 41" src="https://github.com/Ryank2004/the-web-is-for-everyone-interactive-functionality/assets/25478764/622c5b00-66a2-42dd-9646-dfa377d2f0d0">


Alles werkt nog, behalve dat ik tijdens het maken van de HTML 2 aparte menu's heb gemaakt voor mobiel en desktop. Die zijn beide zichtbaar als de CSS uit staat. Het is niet mooi maar ze werken wel allebei. De rest van de website is nog steeds bruikbaar.


