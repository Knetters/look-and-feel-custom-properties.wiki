Ik heb een aantal custom properties geschreven in de styleguide van coding the curbs. Ik heb begrepen dat dit voornamelijk voorkomt in de analyse en in de bouw fase dus daar ga ik wat over vertellen.

# 📯 Analyse
Ik had natuurlijk al heel wat elementen staan die de zelfde kleur of spacing gebruiken dus dat maakte het analyseren makkelijk. Ik heb bijvoorbeeld de zelfde kleur blauw overal gebruikt omdat dit de kleur is die aan ons is toegewezen. Het was dan ook van zelfsprekend dat ik daar een custom property van zou maken. Ik heb van elke kleur die meerdere keren gebruikt wordt of een standaard kleur van coding the curbs is een custom property gemaakt. Ook heb ik drie soorten spacing elementen gevonden die meerdere keerden gebruikt worden.

Ik heb gekenmerkt dat je vaker dingen opnieuw gebruikt dan dat je zelf door hebt. Ik heb meerdere keren gedacht dat ik ze allemaal had opgeschreven om er vervolgens achter te komen dat er nog eentje ontbrak.

# 📯 Bouwen
Alle custom properties heb ik voor het gemak in de root geschreven. Zo kan de gebruiker van de styleguide ze ook makkelijk in een keer copieren.

Dit zijn de custom properties van de knoppen. Hier had ik alleen de kleuren nodig.
```
:root {
    /* Custom properties */
    --blue: #5052c9;
    --green: #00ffec;
    --purple: #833ab4;
    --white: #fff;
    --black: #000;
    --gradient: linear-gradient(90deg, rgba(80,82,194,1) 0%, rgba(131,58,180,1) 100%);
}
```

Dan staat het zo weergegeven in de CSS:

```
.blue-btn {
    background-color: var(--blue);
    color: var(--white);
}

.blue-btn:hover {
    background-color: var(--white);
    color: var(--blue);
    box-shadow: inset 0 0 0 3px var(--blue);
}
```

Het is ook handiger om de naam blauw te onthouden in de plaats van #5052c9. Zo hoef je niet steeds terug te zoeken in de CSS of in de style guide. Heel handig dus.

Bij formulieren heb ik ook met spacing gespeeld. Dit zijn de custom properties die ik heb aangemaakt los van de kleuren:

```
  --small-spacing: .5em;
  --normal-spacing: 1em;
  --large-spacing: 2em;
```

Deze waardes kwamen veel voor in de margin van mijn input velden en daarom heb ik ze duidelijker aangegeven. Ik ben alleen benieuwd welke benaming ik ze moet geven als er een grotere waarde komt. `--mega-spacing`? `--giga-spacing`? Dat is zorgen voor later denk ik. Dit is wat er nu gebruikt wordt.