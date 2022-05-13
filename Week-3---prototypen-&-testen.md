## Introductie

In week 3 gaan we verder met testen, itereren en reflecteren. Deze week is de laatste sessie met Marijn.

Deze week ga ik verder waar ik was gebleven van week 2, namelijk drag and drop met de toetsenbord functie. Uit de test van vorige week kwam duidelijk naar voren dat er veel bugs in zaten, dat de interactie niet helemaal goed verliep en dat de toetsfunctie logica niet klopt voor Marijn.

## Prototype testen

Ook deze week kwam Marijn naar locatie toe om te testen, dit keer was meneer Vasillis wel aanwezig. Net als de vorige keer hebben we de laptop van Marijn aangesloten op een groot scherm en hebben de studenten weer om de beurt zijn linkje ingevuld op zijn laptop.

### Hoe heb ik getest?

Bevindingen van week 2 verbeteren

- instructie interface duidelijke maken
- minder toetsen optie geven
- bugs eruit halen
- prototype functioneel maken
- styling en vormgeving voor werkagenda (Add nonsense)

**Instructie Interface & Add nonsense**
In het vorige proces, was de instructie interface erg onduidelijk omdat er geen volgorde in zat. Het was meer omschreven van wat je ermee kon. Dit keer heb ik het anders aangepakt en heb ik de stappen voor drag and drop genummerd, zodat Marijn gelijk weet hoe hij moet beginnen. Ook heb ik vormgeving toegepast zodat je de toetsen snel kan vinden. Marijn heeft aangeven dat hij voor de ‘drag and drop’ lijst, voor zijn werk agenda wilt hebben. Door het toevoegen van Nonsense lijkt het prototype meer toegankelijk. 

**Minder toetsen optie**
Voorheen had ik de toetsen WER voor omhoog, ASD voor omlaag, spatie voor selecteren, pijltoetsen voor links en rechts en HJKL toetsen voor drop. Dit heb ik gedaan omdat ik twee opties had voor het navigeren in een lijst, eentje door de lijsten en eentje door de elementen ‘bokjes’. Hierdoor had ik de navigeer opties gescheiden gehouden op de toetsenbord, dit was alleen niet heel praktisch voor Marijn. Hij was erg aan het zoeken en het koste hem ook veel moeite. Ook heeft hij aangegeven dat hij HJKL gebruikt voor het navigeren. 

Voor dit probleem heb ik gezocht naar een oplossing, als eerst heb ik onderzoek gedaan naar de tab toets en gekeken of ik dit op een ander manier kan implementeren. Het schrijven voor deze Functionaliteit is niet mogelijk omdat het behandelt wordt door de browser. Om van de dubbele navigeer opties af te zijn (zorgde voor veel bugs), heb ik gebruik gemaakt van een pop-up venster. Dit geeft ook meer overzicht voor elementen droppen.

**Toetsenbord aanpassingen:**

- Toetsen WER omlaag (prototype 2), vervangen naar toetsen H, J (prototype 3)
- Toetsen ASD omhoog (prototype 2), vervangen naar toetsen K, L (prototype 3)
- Pijltoetsen voor links en rechts (prototype 2), weg gelaten bij prototype 3
- Toetsen H,J,K,L voor drop (prototype 2), vervangen naar toetsen N, M (prototype 3)
- Spatie voor selecteren het zelfde gebleven
- tab helaas niet kunnen vervangen, maar de optie klikken op een activiteit met de trackpad en vanuit daar met de toetsenbord verder met droppen.
- sleep optie heb ik er nog wel ingelaten, maar geen uitbreiding op gedaan vanwege gebrek aan weinig informatie op het internet te vinden.

**Bugs fixen & functioneel**

Vorige week hadden we niet veel tijd en moesten we alles in 1 dag doen, waardoor er veel bugs in zaten. Dit kwam vooral door de dubbele navigatie opties, het was moeilijk om dit aan te passen in een korte tijd. Uiteindelijk heb ik de dubbele navigatie opties eruit gehaald op de toetsenbord, hierdoor werkt het prototype functioneel.

**Prototype 3 testen**

Na het verwerken van alle feedback en bevindingen van week 2, werkt mijn prototype functioneel, hopelijk ook voor Marijn. Net als vorige week heb ik verteld, wat ik hebt gemaakt en liet ik Marijn verder zelf mijn prototype onderzoeken. Marijn had in het begin moeite met ‘activiteiten’ te selecteren, hij wist nou niet of hij met tab of juist klikken moest beginnen, beide opties waren mogelijk. Maar ik begreep al snel dat dit voor verwarring kan gaan zorgen, omdat je dan geneigd ben om met de muis verder te gaan bijvoorbeeld. Helaas kon ik geen ander optie vinden voor tab, vandaar dat ik het erin heb gelaten. Verder was het nog wel lastig om de toetsenbord te bedienen voor drag and drop, omdat je veel handelingen moet uitvoeren. Uiteindelijk is het Marijn zowel met de trackpad en toetsenbord gelukt om ‘activiteiten’ te kunnen drag en droppen in de week agenda.

<img src="https://github.com/Hoa0/human-centered-design-2122/blob/main/docs/img/dng-wk3v2final-a.png" width="500">
<img src="https://github.com/Hoa0/human-centered-design-2122/blob/main/docs/img/dng-wk3v2final-b.png" width="500">

**Bevindingen**

- eerste instructie stap, niet logisch
- toetsenbord veel optie, maar het werkt
- trackpad werkt, alleen met moeite
- moment van verplaatsen van een ‘activiteit’ uit een dag, zelfde kleur geven als de ander (geeft aan dat je het daar weer terug kan plaatsten)
- Voor een week inplannen is voldoende
- Lievelingskleur van Marijn, paars
- Observatie medestudent: Mitzy, slim gebruik gemaakt van trackpad waarbij je alleen op de element klikt en houdt vervolgens het element vast totdat je het in juiste vakje (dag) wilt zetten. Door weer op de klikken, wordt het gedropt.
- Observatie medestudent: Tim, slim gebruik gemaakt van snel toetsen HJKL voor navigeren en M toets voor droppen. Verder heeft hij veel extra functionaliteiten toegevoegd zoals, to do list item toevoegen en aanpassen en een leuk muziekje.
- denken aan:
    - Afspraken kunnen afwijzen/ wellicht automatisch
    - Wat gebeurt er als afspraken op dezelfde tijd worden ingepland

**Feedback van Marijn**

- toetsenbord drag and drop, weet niet of het een handige manier is maar het werkt. Het duurde even voordat hij ermee aan de slag kon gaan.
- Focus op de dagen en activiteiten elementen in zijn geheel klopt nog niet, moment wanneer je een activiteit wilt gaan slepen. Veranderd de kleur rood waar je het heen kan droppen. Maar ‘activiteit’ die je uit de lijst haalt op dat moment, heeft geen kleur.

## Conclusie

Tijdens het testen heb ik veel bevindingen kunnen vinden waarmee ik eventueel verder kan onderzoeken, ook heb ik goed geobserveerd bij anderen hoe zij dit doen op een slimme manier. Gelukkig was meneer Vasillis aanwezig bij het testen, waardoor het makkelijk was om de feedback te kunnen verstaan en ook die van de medestudenten.

Het testen ging dit keer iets beter dan de vorige keer, wel had Marijn nog steeds moeite mee met drag and drop, toetsenbord functie. Ik heb bepaalde toetsen weggelaten namelijk, WER en ASD, dit heb ik vervangen met de toetsen HJKL om omlaag en omhoog te kunnen navigeren. Helaas heb ik geen alternatief kunnen vinden voor de tab toets. Waardoor je als eerste stap nog steeds tab of met de trackpad op een element moet klikken, om vervolgens elementen verplaatsen. De combinatie trackpad en toetsenbord voor drag and drop is niet heel handig, het viel mij op dat Marijn de neiging had om verder te gaan met de trackpad i.p.v de toetsenbord. In het prototype zat dit keer geen bugs, het werkt maar het moeite voor Marijn.

**Bevindingen**

- Eerste instructie stap, niet logisch (trackpad en toetsenbord combinatie zorgt voor verwarring)
- slimme oplossingen van medestudenten, drag and drop

**Verbeteren**

- Toetsenbord optie aanpassen, waardoor het onthouden van de toetsen gemakkelijker gaat.
- trackpad uitbreiden, zoals selecteren en verplaatsen door alleen de klikken.