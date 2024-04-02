## Code Conventies

1. Remove trailing white spaces

Geen onnodige spaties achterlaten!

✅
```html
<p>Wel goed!</p>
```
❌
```html
<p>Niet goed </p>
```

2. Class naming

Gebruik specifieke of generieke class names.

✅
```html
.gallery {}
.login {}
.aux {}
.alt {}
```
❌
```html
.hi {}
.hi2 {}
.random {}
.lol {}
```

3. Two space indents

gebruik 2 spaces. Geen tab!

✅
```html
<header>
  <p>Goed zo!</p>
</header>
```
❌
```html
<header>
      <p>Goed zo!</p>
</header>
```

## CSS nesten

Bij css nesten kan je ervoor zorgen dat je in een keer een heel deel van je css kan 'collapsen' hier een voorbeeld:
```CSS
.marketplace { 
  & {
    display: flex;
    justify-content: center;
    align-items: center;
  }

  & h3 {
    font-family: var(--main-font);
    font-weight: lighter;
  }
}
```
In dit stukje is te zien dat de h3 in de class 'marketplace' is genest. Dit maakt het overzichtelijker en je treedt minder in herhaling op. Anders zou je telkens weer '.marketplace' moeten opschrijven en nu hoeft dat niet. Ook zit de 'h3' in de '.marketplace' waardoor je met een klik op de knop de hele css van '.marketplace' dicht kan klappen.

## Custom Properties

Ook maken we gebruik custom properties. Zo hebben we een :root waar allerlei kleuren in staan;
```CSS
:root {
    --primaireKleur: #ffffff;
    --secundaireKleur: #0a3250;
    --tertiaireKleur: #46aa64;
    --mainFont: "AvantGardeGothicMedium";
  }
```
Dit is handig omdat we nu op een punt bovenin het css bestand alle kleuren en basis properties hebben staan, zodat het duidelijk en overzichtelijk is en daarbij is het heel makkelijk om aanpassingen te maken, aangezien je nu maar op 1 plek iets hoeft aan te passen wat verder effect op je hele site heeft. Wat werken een stuk efficienter maakt.

Ook in het 'css nesten' voorbeeld zijn het gebruik van custom properties te zien.
