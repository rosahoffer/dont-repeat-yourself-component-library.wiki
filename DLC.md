## Analyseren

### Project indelen volgende de development lifecycle

Voor deze leertaak heb ik samen met mijn projectgroep de tijd genomen om gezamenlijk de stappen van de development-lifecycle toe te passen op ons project. We zijn samengekomen om de benodigde taken in te vullen in het projectbord dat specifiek is toegewijd aan deze leertaak. Tijdens deze sessie hebben we elk deel van onze 'Development Lifecycle' (dlc) toegewezen aan het projectbord, waarbij ik tags heb gebruikt om aan te geven in welke fase van de dlc elke taak zich bevindt. Dit proces is essentieel om een helder overzicht te krijgen van onze planning. Om een beter beeld te krijgen van onze aanpak, nodig ik je uit om een kijkje te nemen op het volgende screenshot van ons projectbord:

* _Impressie Projectboard Ulti.TV_

<img width="800" alt="Schermafbeelding 2023-11-20 om 14 26 47" src="https://github.com/rosahoffer/dont-repeat-yourself-component-library/assets/112861375/339bd90d-533f-41c1-a92e-e2fb05735bee">

Bekijk [hier](https://github.com/users/Sascha-davidson/projects/3/views/1) het projectboard

### Voortgang en Communicatie

In de loop van onze samenwerking heb ik zorgvuldig de voortgang in de gaten gehouden door regelmatig onze teamleden op de hoogte te stellen van onze activiteiten. In het onderstaande gesprek deel ik de voortgang met mijn team en vraag ik hen naar de vorderingen bij de bouw van onze geselecteerde componenten.

<img width="800" alt="Schermafbeelding 2023-11-29 om 10 43 37" src="https://github.com/rosahoffer/dont-repeat-yourself-component-library/assets/112861375/c77c22ea-4507-4113-aaa9-e810b9b494ac">

Gedurende het project heb ik regelmatig de stand van zaken gepeild, bijvoorbeeld door te informeren naar de voortgang van het creëren van een library. Tevens deel ik met mijn team wat ik zelf heb bijgedragen. Helaas heb ik weinig respons ontvangen, waardoor ik niet goed op de hoogte ben van de activiteiten en voortgang van de rest van het team.

Om helderheid te verkrijgen, heb ik besloten om in Microsoft Teams de vraag te stellen of het überhaupt noodzakelijk is om deze week een sprintreview te houden met de opdrachtgever, gezien de beperkte vooruitgang die is geboekt. Het is mijn streven om de communicatie te verbeteren en samen tot effectievere resultaten te komen.

<img width="800" alt="Schermafbeelding 2023-11-29 om 10 56 52" src="https://github.com/rosahoffer/dont-repeat-yourself-component-library/assets/112861375/f20750ce-aacb-43e0-9126-03c1b0105c3b">

## Ontwerpen

### Atomic Design

Atomic Design is gebaseerd op het idee van het opbreken van de UI in kleinere, herbruikbare bouwstenen. Deze bouwstenen worden op een hiërarchische manier georganiseerd en vormen samen de complete gebruikersinterface. De termen die worden gebruikt in Atomic Design zijn geïnspireerd op de structuur van atomen in de natuurkunde, en ze omvatten: Atomen, Moleculen, Organismen, Templates en Pagina's.

Om het Atomic Design-principe toe te passen op mijn navigatiebalk-component heb ik een hieronder een manier om dit te organiseren:


**Atomen:** 

* Icon (De SVG-pictogrammen voor Home, All Players, All Teams, All Tournaments, Current Tournament).

**Moleculen:**

* LinkWithIcon: Een combinatie van een Icoon en een tekstlink.

**Organismen:**

* NavigationBar: Bevat de vijf LinkWithIcon-moleculen.


***


_**Atomic Design** Navigatiebalk Component:_

<img width="300" alt="Schermafbeelding 2023-11-23 om 16 06 37" src="https://github.com/rosahoffer/dont-repeat-yourself-component-library/assets/112861375/0fb50060-9a6e-446a-b4ce-d2ddb455a28a">


## Bouwen

### Atomic Design in de Bouwfase

Tijdens de bouwfase heb ik mijn focus gelegd op het implementeren van Atomic Design in mijn navigatiebalk-component. Om dit te bereiken, heb ik eerst een mapstructuur uitgewerkt om een duidelijk beeld te krijgen van waar ik elk onderdeel moet plaatsen binnen de Atomic Design-structuur. Hieronder staat een voorbeeld van deze structuur:

```plaintext
src/
|-- components/
|   |-- atoms/
|   |   |-- Icon.svelte
|   |
|   |-- molecules/
|   |   |-- LinkWithIcon.svelte
|   |
|   |-- organisms/
|       |-- NavigationBar.svelte
|
|-- routes/
|   |-- page.svelte
|
|-- static/
|   |-- styles/
|   |   |-- global.css
|
|-- app.html
```

Ik heb alle "icons" in mijn navigatiebalk verdeeld over atoms en hier alle SVG's geplaatst. Vervolgens heb ik in molecules alle atoms ingeladen in mijn document en deze bestanden "buttons" genoemd. Daarna heb ik in organisms de NavigationBar opgemaakt door alle moleculen in te laden. Ten slotte heb ik de complete navigatiebalk ingeladen in mijn page.svelte. Hier is een voorbeeld van de opmaak van de navigatiebalk:

```svelte
<script>
    import HomeButton from '/src/components/molecules/HomeButton.svelte';
    import AllPlayersButton from '/src/components/molecules/AllPlayersButton.svelte';
    import AllTeamsButton from '/src/components/molecules/AllTeamsButton.svelte';
    import AllTournamentsButton from '/src/components/molecules/AllTournamentsButton.svelte';
    import CurrentTournamentButton from '/src/components/molecules/CurrentTournamentButton.svelte';
</script>
  
<main>
    <section>
        <nav aria-label="Main Navigation">
            <HomeButton />
            <AllPlayersButton />
            <AllTeamsButton />
            <AllTournamentsButton />
            <CurrentTournamentButton />
        </nav>
    </section>
</main>
```

Dit gestructureerde ontwerp volgens het Atomic Design-principe helpt bij het organiseren en begrijpen van de codebase. Bekijk [hier](https://github.com/rosahoffer/dont-repeat-yourself-component-building-block/tree/main/src/components) de code van mijn component.
