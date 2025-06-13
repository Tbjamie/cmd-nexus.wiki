# Design Rationale

## "Het resultaat is beter dan ik van had kunnen dromen" – R. Merkuur

## Opdrachtgever

**Ronald Merkuur** (vertegenwoordigd CMD)

---

## De Opdracht

- Vinden van betrouwbare CMD-kennis  
- Oplossen van het probleem van overload aan onjuiste info  
- Opslaan van kennis en makkelijk terugvinden  
- Plek voor docenten om kennis toe te voegen voor studenten  
- Inzicht in vakkenstructuren en verspreidde kennis binnen CMD

---

### Doel

Ons ontwerp richt zich op het ondersteunen van studenten bij het sneller en betrouwbaarder vinden van relevante informatie, afgestemd op hun kennisniveau en persoonlijke leerbehoeften. We hebben een platform ontwikkeld dat werkt met een conversational interface, waarmee studenten op basis van eenvoudige vragen automatisch worden doorgeleid naar passende kenniskaarten.

Voor docenten biedt het systeem inzicht in welke kaarten gekoppeld zijn aan vakken, categorieën en thema’s binnen de opleiding. Zo ontstaat er een centrale kennisstructuur waar beide doelgroepen profijt van hebben. Het idee van de kaarten is deels geïnspireerd op verzamelkaarten (zoals Pokémon-kaarten), maar dan functioneel en informatief.

**Primaire doelgroep:** eerste- en tweedejaars hbo-studenten  
**Secundaire doelgroep:** docenten binnen de opleiding

---

## Onderzoek en Inspiratie

Voor dit project hebben we ons verdiept in bestaande zoekervaringen zoals ChatGPT, Google en andere zoekmachines. Hieruit hebben we best practices gehaald om een soepele, overzichtelijke en herkenbare zoekervaring te creëren. Ook hebben we onderzoek gedaan naar conversational design, zodat gebruikers eenvoudig via natuurlijke vragen en antwoorden hun weg kunnen vinden, zelfs als ze nog niet precies weten waar ze naar op zoek zijn.

Qua inspiratie hebben we gekeken naar moderne en futuristische designtrends, met voorbeelden zoals ChatGPT, Apple, Vercel en Framer. Daarnaast hebben we uitgebreid onderzoek gedaan binnen de opleiding zelf. We hebben studenten uit verschillende jaarlagen en docenten geïnterviewd om inzicht te krijgen in de knelpunten van het bestaande systeem. Hun feedback vormde de basis voor een verbeterde userflow en gaf ons een duidelijk kader om het ontwerp op te baseren.

---

## Uitgangspunten

### Ontwerp

- **Kleurgebruik**  
  We kozen voor een futuristisch kleurenschema dat aansluit bij de stijl die gebruikers herkennen van AI-assistenten en chatbot-interfaces. Dit geeft een vernieuwend en ‘tof’ gevoel, in tegenstelling tot standaard schoolwebsites, zoals CMD methods. Dit gevoel van moderniteit en herkenning sluit ook aan bij de uitstraling van CMD en versterkt het vertrouwen in het systeem.

- **Typografie**  
  We hebben gekozen voor het lettertype *Geist*, een modern en goed leesbaar webfont dat de professionele uitstraling van het platform versterkt. De keuze draagt bij aan de leesbaarheid en maakt het platform toegankelijker voor langere sessies.

- **Lay-out en structuur**  
  We hanteerden het principe *one primary action per screen* om de gebruiker telkens één duidelijke stap aan te bieden. Hierdoor ontstaat er rust en focus. De overzichtspagina’s zijn gestructureerd op basis van bewezen UX-principes die we haalden uit onderzoek naar zoekmachines.

- **Vormgeving & stijl**  
  De vormgeving sluit goed aan bij de doelgroep. Studenten herkennen de stijl uit populaire AI-tools zoals ChatGPT en Notion. Het zorgt voor een gevoel van vertrouwen en aansluiting bij hun digitale belevingswereld, én bij de uitstraling van CMD zelf.

---

## Het Product

### Concept

Het platform werkt als een digitale kennisverkenner. Gebruikers stellen vragen in natuurlijke taal via een conversational interface, waarna het systeem automatisch relevante kenniskaarten toont. Deze kaarten bevatten beknopte en betrouwbare informatie over CMD-gerelateerde onderwerpen, gekoppeld aan thema’s, vakken en leerdoelen.

De kaarten zijn ontworpen als verzamelkaarten, maar dan met een duidelijke functionele insteek. Ze helpen studenten om complexe informatie snel te begrijpen en zijn visueel aantrekkelijk vormgegeven om het leerproces te stimuleren.

<img width="1440" alt="Screenshot 2025-06-13 at 10 13 34" src="https://github.com/user-attachments/assets/7241e73d-4fbf-4e44-aad8-080bd8914aa5" />

### Details

- Kenniskaarten zijn voorzien van metadata zoals thema, vak, niveau, en auteur.  
- Elke kaart is ontworpen volgens een consistent visueel sjabloon.  
- Via tags en filters kunnen kaarten worden gegroepeerd en teruggevonden.  
- Het platform biedt twee hoofdingangen: AI-zoekfunctie en handmatig bladeren via overzichtspagina’s.

<img width="1440" alt="Screenshot 2025-06-13 at 10 14 12" src="https://github.com/user-attachments/assets/8728bf4f-6ee0-49ac-af42-d77fc4f28bf1" />

<img width="1439" alt="Screenshot 2025-06-13 at 10 14 29" src="https://github.com/user-attachments/assets/a78969da-283f-47de-8aa6-5634adf3a911" />

---

## De Techniek

### Concept

We hebben gekozen voor moderne, schaalbare technologieën die het mogelijk maken om snel en soepel te werken met dynamische content, AI-functionaliteit en snelle interacties. Het uitgangspunt hierbij was een snelle laadtijd, gebruiksvriendelijkheid en uitbreidbaarheid.

**We hebben SvelteKit gebruikt vanwege de reactivity en performance en omdat het een makkelijk framework is om in te stappen.** Hierdoor konden we snel itereren en experimenteren met component-gebaseerde opbouw, zonder concessies te doen aan kwaliteit.

### Details

- **Framework:** SvelteKit  
- **Taal:** TypeScript  
- **Opbouw:** Component-gebaseerd  
- **AI-integratie:** Via een eenvoudige conversational search-interface die in de toekomst gekoppeld kan worden aan externe bronnen zoals GPT of HvA-bronnen  
- **Performance:** Client-side rendering waar nodig, met fallback naar SSR voor snelheid

Toekomstige uitbreidingen, zoals authenticatie via HvA en bookmarksynchronisatie over devices, zijn technisch voorbereid.

---

## Gebruikerservaring (UX)

Gebruiksvriendelijkheid stond centraal in dit project. Door het gebruik van één primaire actie per scherm en het vermijden van overbodige navigatie, blijft de interface helder en doelgericht. Gebruikers kunnen eenvoudig wisselen tussen de Search en een overzichtsmodus met filters, zodat ze zelf grip houden op hun zoekproces.

We hebben gedeeltelijk rekening gehouden met toegankelijkheid. De interface is goed te navigeren met het toetsenbord (tab-functionality), maar we erkennen dat dit niet het hoofdfocuspunt is geweest in het ontwerp.

---

## Technische en Praktische Overwegingen

Tijd was de grootste beperking in dit project. De eerste twee van de vijf weken zijn besteed aan doelgroeponderzoek, het opstellen van de userflow en het verwerken van feedback. Wekelijks ontvingen we input van onze opdrachtgever (Ronald), waarmee we direct aan de slag gingen.

De keuzes voor techniek, interface en structuur zijn steeds afgewogen tegen de beschikbare tijd, haalbaarheid en het beoogde eindresultaat.

We hebben het gebruik van AI vermijdt om onafhankelijk te zijn van derde partijen. Dit resulteert in een 100% uptime, goede veiligheid en hoge performance.  

---

## Feedback en Iteratie

Gedurende het project hadden we wekelijks overleg met onze opdrachtgever. Op basis van zijn feedback hebben we verschillende aspecten van het ontwerp aangepast, zoals de userflow, designkeuzes, functies, visuele hiërarchie, evenals de stijl en sfeer van de kenniskaarten. Hoewel we altijd onze eigen visie en afwegingen hebben meegenomen, was zijn input waardevol en nuttig ter inspiratie in het proces.

---

## Aanbevelingen vanuit Team Nexus

- Herstructureren database door foutgevoelige structuur (Neem contact op met Jamie Tirbeni)  
- Gerelateerde kaarten binnen het thema tonen  
- Sorteerfunctionaliteit toevoegen  
- Account maken / koppeling met HvA voor collectie/bookmark-toegang op meerdere devices  
- Kleine bugfixes  
- Filterfunctie werkend maken  
- Dark/Light mode  
- Verwijderfunctie voor bookmarks  
- Layout voor thema- en categoriepagina's optimaliseren
