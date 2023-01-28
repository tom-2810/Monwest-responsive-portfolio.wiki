## 📲 Mobile first
Met mobile first verwerk je eerst alle content in een 1 column layout. Dit betekent dat je goed moet nadenken wat voor hiërarchie je wilt toepassen. Welke elementen zijn het belangrijkst en wat wil je dat de gebruiker doet?
Deze manier van werken was nieuw voor mij. Ik ben namelijk gewend om eerst alles op een groot scherm te positioneren en later te rangschikken voor kleinere formaten. Nu ik eerst de waarden voor mobile bovenaan mijn stylesheet had staan, haalde ik dit soms nog door elkaar. Ik werkte de waarde voor smalle schermen bij, terwijl ik mijn browser nog op groot had staan. Naarmate het product vorderde wende ik hieraan en zie ik er voordelen in. Zowel desktop first als mobile first hebben hun voor- en nadelen.
Aangezien we binnen dit project mobile first werkte en de website een one-page design had, kon ik het enigszins eenvoudig responsive maken.
Ik heb slechts één media query hoeven te gebruiken.
```css
@media only screen and (min-width: 800px)
```
Voor volgende projecten wil ik em gaan toepassen in plaats van px, zodat het resultaat voorspelbaarder word op diverse apparaten.

## 🗒️ Stylesheet structuur

Net zoals bij andere projecten vind ik het fijn om met custom properties te werken. Deze heb ik gebasseerd op het ontwerp van de opdrachtgever.
```css
    --default-width: 85vw;
    --max-width: 85rem;

    --medium-radius: 35px;
    --small-radius: 15px;

    --medium-size: 1.5rem;
    --large-size: 2rem;
    --larger-size: 4rem;
    --largest-size: 7rem;

    --c-default-text: #342C33;
    --c-text-gradient: linear-gradient(93.17deg, #F389BA 3.05%, #4DC9FF 80.27%);
    --c-header-gradient: linear-gradient(287.32deg, #FFDAEB 27.79%, #98DFFE 108.92%);
    --c-mid-pink: #F389BA;
    --c-pink: #F72585;
    --c-light-pink: #FFF0F7;
    --c-blue: #98DFFE;

    --border: 1.5px solid #342C33;
    --box-shadow: 0px 3px 0px #342C33;
```

Naast mobile first heb ik de stylesheet zo opgesteld, dat alle bijbehorende classes en id's bij elkaar staan. En met een paar comments probeer ik beter overzicht te creëren tussen onderdelen, zoals "page section" die enkel alle sections in volgorde bevat en "animations" die vanzelfsprekend alle keyframes aankondigd. Ditzelfde heb ik toegepast in de media query voor desktop.

Door middel van een simpele keyframe animatie laat ik dit handje zwaaien, wat ik een leuke toevoeging vind aan het speelse ontwerp.

![wave](https://user-images.githubusercontent.com/112861614/215275281-038c1d7f-9346-4a57-960c-1600c90c8568.gif)

```css
@keyframes wave {
    0% {
        transform: rotate(0);
    }

    50% {
        transform: rotate(-10deg);
    }

    100% {
        transform: rotate(0);

    }
}
```

## 🎞️ Fullscreen

Eén van mijn eigen invullingen is het tot fullscreen maken van een afbeelding. Dit heb ik gedaan door middel van transforms. Hier vroegen ook de opdrachtgevers naar en gaven aan dat transforms beter zijn voor de performance in vergelijking met width en height. Dit komt omdat een translate slechts dat element verplaatst, terwijl width en height alle elementen opnieuw laat "tekenen".

```js
    let featuredContainerX = featuredContainer.getBoundingClientRect().left;
    let featuredContainerY = featuredContainer.getBoundingClientRect().top;
```

```js
if(featuredFullscreen.classList.contains("open")) {
        featuredFullscreen.style.transform = null;
    } else {
    document.querySelector("main").style.overflowX = "visible";

        featuredFullscreen.style.transform = `translateX(-${featuredContainerX}px) translateY(-${featuredContainerY}px)`;
    }
```