## Analyseren

Deze sprint trapten we af met een nieuw semester over Data-driven-web. Het doel van deze sprint was ons visitekaartje uit sprint 1 nu server-side te maken in plaats van statisch in het begin. Vandaag waren we voornamelijk de software aan het installeren. Om te beginnen met Node: dit multiplatform maakt het mogelijk om javascript vanaf de server uit te laten voeren. Dit installeerde ik en forkte daarna de repository. Deze pakketbron opende ik vervolgens met VS Code en opende ik voor het eerst de terminal binnen deze applicatie. Ik had voorheen weleens de terminal van MacOS geopend vanuit interesse, maar nu ging ik daadwerkelijk een commando op uitvoeren. Zoals vertelt in het college voerde ik de regels: npm install & npm start uit. Hieruit kreeg ik een lokale url genaamd: localhost:8000.

## Ontwerpen

Voor het ontwerpen wilde ik een herontwerp en besloot te beginnen met schetsen. Voor mobiel, tablet en desktop. Eventueel een aantal knoppen voor toegankelijkheid en een navigatie voor wanneer dat nodig is.
 
<img width="320" alt="Schermafbeelding 2023-02-10 om 13 06 45" src="https://user-images.githubusercontent.com/89298385/218088659-0e04a61a-2f15-4aea-81fe-7e5e2b7cde96.png">

[Figma ontwerp](https://www.figma.com/file/6d0swUWZxpbSh3w58pmsjw/sprint-7_visitekaartje?node-id=0%3A1&t=bcVLimplBSf5rA6c-1)

## Bouwen

Voor het bouwen heb ik direct custom properties toegepast 

```css
    /* units (em) */
    --u-nano: 0.1em;
    --u-micro: 0.25em;
    --u-small: 0.375em;
    --u-medium: 0.5em;
    --u-default: 1em;
    --u-large: 2em;
}
```

## Integreren

Zodra de eerste code gemaakt was, ging ik door middel van Github Desktop mijn code uploaden. 
Zoals aangegeven ging ik gebruik maken van Cyclic om mijn node omgeving online te zetten. 

## Testen

Ik heb mijn eerste versie getest met de Lighthouse tool om te controleren of mijn resultaat toegankelijk was. 
Met een score van 94% was die bijna perfect volgens Lighthouse. Het bleek dat alleen linkjes een label moesten krijgen om zo herkenbaar te zijn voor screenreaders.

<img width="320" alt="Schermafbeelding 2023-02-10 om 12 53 46" src="https://user-images.githubusercontent.com/89298385/218089498-bc98095e-c8cd-4a7d-b31a-018138cf472d.png">
