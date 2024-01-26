Bij dit project werd het aangeraden om mobile first te beginnen met het schrijven van de HTML & CSS. Om deze reden ben ik ook begonnen met het maken van de pagina voor mobile en kleinere schermen. 

Zoals bij het begin van elk project ben ik begonnen met het schrijven van alle HTML elementen, ook heb ik gelijk de map met assets die we gekregen hadden van Jesse toegevoegd aan het project. 
***

## Mobile First 📱 

Na alle HTML te hebben geschreven ben ik begonnen met het stylen van de mobiele weergave, ik heb dit aan de hand van de browser inspector gedaan en geprobeerd totdat het er in mijn ogen mooi uit zag. Ik heb dus aan de hand van de browser inspector de responsiveness getest en gebouwd. Kwa breakpoints heb ik geprobeerd de weergave steeds wat breder gemaakt totdat het er lelijk uit zou zien, op die momenten heb ik dus breakpoints toegevoegd en natuurlijk styling zodat het er weer netjes uit zou zien. 

Tijdens het maken van de one col layout heb ik het met Krijn over de responsivness van de website gehad en heeft Krijn een aantal suggesties gedaan om mijn CSS en Responsivness uiteindelijk beter te maken. (Zie [suggesties](https://github.com/Jason2426/the-startup-responsive-interactieve-website/wiki/Bouwen-%F0%9F%8F%97%EF%B8%8F#suggesties-))


```
Breakpoints 

First bp :  528px 

Second bp :  800px

Third bp : 1096px 

Last bp : 1200px


```

*** 

## Card Interaction 🃏 

Voor de steps section wil ik graag een carousel bouwen aan de hand van CSS Scroll snap, zie de onderstaande links bij bronnen. Daarnaast wil ik het ook zo maken dat de carousel automatisch na een bepaald aantal seconden naar de volgende slide/card gaat. De carousel moet ook een pager hebben zodat de gebruiker bijvoorbeeld op mobiel weet bij welke stap die is.

Zie hieronder hoe ik de CSS Scroll snap property toepas. 

```css

    .carousel {
        display: flex;
        gap: 50px; /* Spacing between cards */
        overflow: auto;
        scroll-snap-type: x mandatory; /* The visual viewport of this scroll container must snap to a snap position if it isn't currently scrolled. */
        scroll-behavior: smooth;
        scroll-padding: 0 24px;
    }

    .card {
        min-width: 350px;
        margin-top: calc(var(--primary-spacing) * 2);
        margin-bottom: calc(var(--secondary-spacing) + var(--primary-spacing));
        border-radius: calc(var(--primary-spacing) - 0.5em);
        outline: solid 0.5px;
        outline-color: #969691;
        scroll-snap-align: center;
    }

``` 

* [Scroll Snap Carousel with Indicator ](https://codepen.io/nolanlawson/pen/pGLvJp)

* [Scroll Snap tutorial van Krijn](https://codepen.io/krijnhoetmer/pen/qBgGwLB?editors=1100)
***

## Hamburger Menu met JavaScript 

Voor het maken van de hamburger menu heb ik simpele javascript code gebruikt, die je hieronder kunt bekijken. Voorgaande projecten heb ik nog nooit een echt werkend interactief element kunnen bouwen dus dit was de eerste keer en het is gelukt 😸 

```js 


const menu = document.querySelector(".menu");
const menuItems = document.querySelectorAll(".menuItem");
const hamburger= document.querySelector(".hamburger");
const closeIcon= document.querySelector(".closeIcon");
const menuIcon = document.querySelector(".menuIcon");
const menuLabel = document.querySelector(".menuLabel");

// const hideItem = document.querySelector(".hideItem");

function toggleMenu() {
  if (menu.classList.contains("showMenu")) {
    menu.classList.remove("showMenu");
    closeIcon.hidden = true;
    menuIcon.hidden = false;
    menuLabel.hidden = false;
    
  } else {
    menu.classList.add("showMenu");
    closeIcon.hidden = false;
    menuIcon.hidden = true;
    menuLabel.hidden = true;
  }
}

hamburger.addEventListener("click", toggleMenu);

```

## Suggesties 💡

Krijn heeft een aantal suggesties gedaan tijdens dat ik aan het bouwen was van het project onder andere de vrij nieuwe [scroll driven animations met CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations) hij vertelde dat het vet zou zijn als ik mijn scroll indicator met de nieuwe methode zou kunnen maken maar ik vond het nog lastig om het te combineren met de code die ik al had.
[Link met voorbeeld van een scroll driven animation](https://12daysofweb.dev/2023/css-scroll-driven-animations/)

<img width="989" alt="Screenshot 2024-01-22 at 11 46 11" src="https://github.com/Jason2426/the-startup-responsive-interactieve-website/assets/143999883/8de7a1b7-e61a-46cf-830a-fcff4a5486f9">

<img width="989" alt="Screenshot 2024-01-22 at 11 53 23" src="https://github.com/Jason2426/the-startup-responsive-interactieve-website/assets/143999883/dda353a4-f785-4efc-8299-af29a5ddb366">


## Bronnen 🔗 

* [CSS Scroll Snap](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap)

* [CSS Scroll Snap Type](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-snap-type)

* [CSS Scroll Snap Margin](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-margin)

* [Scroll Snap Example on CodePen](https://codepen.io/steeven7/pen/bGvLdje?editors=1010)

* [Mastering The CSS Scroll Snap Property](https://dev.to/joanayebola/mastering-the-css-scroll-snap-property-135a)

* [Refactoring HTML and CSS](https://christinatruong.medium.com/refactoring-html-and-css-69de73a5fb88)

* [Scroll Snap Carousel with Indicator ](https://codepen.io/nolanlawson/pen/pGLvJp)

* [Scroll Snap tutorial van Krijn](https://codepen.io/krijnhoetmer/pen/qBgGwLB?editors=1100)

* [Scroll driven animations van Krijn ](https://scroll-driven-animations.style/)

*** 
