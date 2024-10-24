# New York Pizza
<img width="1248" alt="image" src="https://github.com/user-attachments/assets/9c0a9590-5725-4b56-bca4-0765d6dfd059">

### Waarom New York Pizza?
Eerst wou ik eigenlijk mijn voetbal club zijn site reviewen voor toegangkelijkheid. Maar hoe leuk me dit ook leek, was ik eigenlijk vooral benieuwd naar hoe toegangkelijk mijn bijbaantje zijn site nou echt is. Iedereen ooit met welke beperking dan ook zou een pizza moeten kunnen bestellen. Vandaar de keuze om de site van mijn bijbaantje te pakken. 

## Lighthouse Test
<img width="1244" alt="image" src="https://github.com/user-attachments/assets/0150a420-71fc-4267-8cb5-0c496ddd4242">
Oei 😅. Eigenlijk is dat het enige wat ervan te zeggen. 
<img width="745" alt="image" src="https://github.com/user-attachments/assets/33577676-9a5e-432e-b85f-622a5a6255d2">
<img width="706" alt="image" src="https://github.com/user-attachments/assets/6ee09786-0026-4d44-8d40-20e785300894">

#### Fouten
* De buttons hebben geen naam waardoor ze lezen als 'button' ipv winkelmandje etc. Dit maakt het dus onmogelijk voor een gebruiker om te weten op welke knop ze klikken: **Mogelijk opgelost met button ID Of Title?**
* Hetzelfde als hierboven geld voor de images. De images worden gelezen als image ipv te vertellen waar ze naartoe lijden: **Opgelost met een alt attribute of een ID**
* User scalable op 0, dit betekent dat het niet mogelijk is om in te zoomen op de site. **Verwijderen van user scalable?**
* De knoppen zelf hebben een te smalle plek om op te klikken: **Href in image vergroten en op postition absolute zetten**
* Er zijn een aantal contrast foutjes die ervoor zorgen dat het moeilijk te lezen is: **Color: (Scherpere kleur)**
* Geen lang attribute. Dit zorgt ervoor dat hij de site voorleest in de default langauge van de screen reader(bijvoorbeeld engels Terwijl de site staat in NL): **Lang attribute toevoegen bij site.**
* List items zitten niet in een UL of OL!? Deze zelf is zoizo een unieke keuze, niet alleen is dit geen semantische html, ik vind het knap dat dit uberhaupt werkt. Nu skipt de screenreader deze list eigenlijk helemaal: **List items in Ul zetten**
#### Goed
* H1, H2 enzovoort in goeie volgorde
* Html heeft een titel
* Geen tabindex heeft een waarde lager dan 0. Dit zorgt ervoor dat je er dus volledig doorheen kan scrollen.

## Handmatige test

Gebruikt van: https://web.dev/articles/how-to-review

Een van de belangrijkste dingen en grootste wat me eigenlijk meteen opvalt, is toen ik tab drukte in de site. De site start met een vragen tot cookie pop-up die je niet kan aanklikken omdat de tab zich bevind op de site zelf, en de optie om de cookies te accepteren nooit kan worden aangeklikt.

<img width="1250" alt="image" src="https://github.com/user-attachments/assets/54fed7fc-7423-4e2a-8199-807d9170146e">

Het is niet mogelijk om een store te kiezen om vanuit te bestellen.

<img width="1234" alt="image" src="https://github.com/user-attachments/assets/b7d3ad4b-7ae2-493b-b3ce-9cf507b630bd">

### Screen Reader Test / interactive elements en headings and landmarks

Download NVDA: https://www.nvaccess.org/download/

* Tijdens het gebruik van NVDA probeerde ik door de header heen te scrollen. Bij elke button gaf hij grofweg  een beschrijving van de button, behalve
bij de store button. Hierbij zij hij "Button Visited Link"
* Wanneer je Op H klikt (Skippen door heading volgens deze [Video](https://www.youtube.com/watch?v=Jao3s_CwdRU&t=149s)) Skipt hij de NEW! Kop, waardoor je nooit hoort welke pizza's nieuw zijn. 
* Verder kan jij vrij goed erdoorheen scrollen met screen reader en is het vrij accesible. 
* Ik zou eigenlijk nog de andere paginas willen reviewen en vooral de store, maar het is dus zegmaar ONMOGELIJK om bij de store te komen. Wanneer je een pizza besteld dan word hij toegevoegd aan het winkelmandje WAAR JE DUS NIET BIJ KAN. Want de screenreader leest de store: "Button visited link"
* Vet handig dus. Je kan komen bij pizza's maar het daadwerkelijke bestellen (Waar ze geld aan verdienen) kom je dus nooit.

### Conclusie
De site voor bijvoorbeeld mensen die niet kunnen zien (of enorm slecht zient), zouden deze site niet kunnen gebruiken. Wat vgm een vrij grote groep is. Je kan altijd wel zien waar je je bevond met de TAB knop, en dat er geen TABINDEX onder de 0 is zorgde ervoor dat je vrijwel overal kon komen.

Wat vind ik? Het is meer accesible dan dat de Lighthouse test zegt. Wel skippen ze een enorm belangrijk deel wat je eigenlijk voor een site dat uiteindelijk zijn doel is om iets te verkopen, je niet kan missen. Dus moeten ze gebruik maken van Aria-Labels


