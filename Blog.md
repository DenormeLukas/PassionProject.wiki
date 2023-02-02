# Week 1

De eerste week diende voornamelijk om mijn concept op punt te zetten en onderzoek te doen naar mogelijke technologiën.

Er werd als eerste geëxperimenteerd binnen Unity om een heel simpele demo samen te stellen. Dit deed ik om een 2D-project te verkennen en de basis te begrijpen. Het lukte me al snel om een simpel karakter te laten bewegen. Het karakter kan links - , rechts lopen en springen. 

Het werd me daarna wat onduidelijk waar ik me moest op focussen. Ik besloot mijn coach, Wouter, te contacteren om eens samen te zitten.

Tijdens dit consult, op woensdag 11/01, werden meerdere dingen duidelijk:

- Ik diende een duidelijke planning voor mezelf te maken. Waarin ik aangeef wanneer ik wat zou doen. Dit zou helpen om structuur te brengen in mijn proces en me een beter beeld geven van mijn doelen. Dit werd deze week in orde gebracht voor komende week, ik besloot om week per week te werken.

- Er werd ook opnieuw gepraat over het idee van cross-platforming. De game uitbrengen op meerdere platformen en elk platform uniek te gaan gebruiken met wat het te bieden heeft. Hierover werd ook verder onderzoek gedaan. Specifiek op de combinatie van mobiel en pc.

- Mijn concept was nog niet "diep" genoeg. De basis was er maar het miste iets. Een unieke mechanic bijvoorbeeld. Dit is iets waar ik nog steeds moeite mee heb. Ik hoop dan ook door onderzoek iets te vinden.

Om een unieke touch/mechanic aan mijn game te geven besloot ik om verschillende mogelijkheden te onderzoeken. Ik kijk wat er mogelijk is op elk platform en hoe ik creatief gebruik maak van deze mogelijkheden. Na veel research is de unieke mechanic voor mij nog steeds wat onduidelijk.

# Week 2

## Maandag

Na veel brainstormen lukte het me maandag om wat unieke mechanics te bedenken. Er was het idee waarbij de speler zijn/haar beeld kon aanpassen en zo het level beïnvloeden. Er was ook het idee om bepaalde kleuren te kunnen 'verdienen' en aan de hand van die kleuren puzzels op te lossen. Een uitgebreidere uitleg kan je terug vinden in mijn technology research.

Ik voegde ook een simpele manier toe om te kijken als de speler al dan niet kleur aanraakt. Door de color van de sprite renderer component te vergelijken met zwart. Indien het niet zwart was, begon de speler opnieuw.

## Dinsdag

Op consult werd duidelijk dat het 'verdienen' van kleuren en deze gebruiken geen al te goed idee was. Het voegt weinig unieks toe en onderscheid mijn game niet van anderen. Dit snapte ik volledig.
Het idee van spelen met brightness en blending modes bleek wel meteen een goed vertrek punt. 
Het manipuleren van de 'view' was een interessant gegeven. Dit was dus mijn main focus in de komende dagen.

In de namiddag probeerde ik dan ook een al wat onderzoek te doen rondom het manipuleren van het beeld. Ik kwam hier allerlei dingen tegen zoals Image Effects, Post Processing etc.

## Woensdag

Vandaag werd er geprobeerd om een demo, met de helderheid/exposure, werkende te krijgen. Ik probeerde alle opties, zijnde Image Effect, Post Processing. Niks hiervan leek te werken. Meerdere tutorials en manieren van aanpak liepen dood. Dit was voor mij zeer demotiverend en voelde als tijdverlies.

Ik besloot hier even afstand van te doen.

## Donderdag

Omdat het voelde alsof ik vast zat met de verschillende manipulaties van het beeld, besloot ik om echt progressie te maken. Ik koos ervoor om mij in te zetten op level design en andere basic mechanics toe te voegen.

Ik deed research naar Tilemapping, een manier waarbij je een Tilepallete maakt aan de hand van een spritesheet. Vanuit deze tilepalette kan je als het ware schilderen op het grid om zo een level te ontwerpen. Het maken en implementeren van de spritesheet in de tilemapping verliep zeer vlot.

Verder deed ik ook onderzoek naar het animeren van spritesheets. Ook hier meer informatie over in mijn Technology Research.
Ik maakte een spritesheet voor mijn karakter en implementeerde animaties bij het wandelen en springen.

## Vrijdag

Door de toevoeging van tilemaps werkte mijn vorige systeem niet meer. Ik kon niet meer het kleur van de sprite renderer checken aangezien er nu gewerkt werd met een spritesheet en tilepalette. Ik moest hier een alternatief voor vinden.

Uiteindelijk vond ik volgende oplossing. Ik check constant de positie van de collision van mijn speler met de grond. Die positie wordt vertaald naar de positie van de sprite in het tilepalette. Van dit 'vierkant'/'sprite' binnen het tilepalette werd van alle pixels samen een kleur genomen. Dit was het gemiddelde kleur van de sprite. Dit was dan ook het kleur die ik kon vergelijken met zwart. Indien het gemiddelde kleur geen zwart was, dan begon de speler opnieuw.

Ik ben zelf zeer trots op deze oplossing.

## Weekend

Ik heb deze week veel stress gehad rondom dit project. Het vlot niet zoals ik had gehoopt en geraak hier moeilijk uit. Het vastzitten op de unieke mechanics houdt me tegen om echt progressie te maken binnen de game. Ik heb ook het gevoel dat ik door deze blokkade me op de verkeerde dingen focus. 

Ik heb een werkend level design maar niks van mijn unieke mechanics werkt en ik zie ook niet onmiddellijk een oplossing.

Dit weekend onderzocht ik verder de mogelijkheden van Post Processing in de hoop dat dit meer helderheid binnen mijn project zal creëren. 

Na lang onderzoek kwam ik tot een conclusie. Post Processing, wat ik nodig had om de 'view' te manipulereen, werkte niet op mijn huidige versie. Ik moest dus een nieuwere editor installeren.

Na het verwijderen van mijn unity editor en het installeren van een nieuwere versie, ontdekte ik nogal wat problemen. Eenmaal ik via Unity Hub een nieuwe editor had geïnstalleerd, werd het niet mogelijk om een project te openen of aan te maken.

Er was geen toegang tot de package manager of er was geen aanwezig. Na het kijken in de libraries zag ik dat er geen aanwezig was. Na lang hierop vast te zitten werd het probleem duidelijk. Meerdere mensen hadden dit voorgehad. Installeren via Unity Hub is niet altijd even volledig + worden veel dingen intern door Apple geblokkeerd. 

Ik las dat het tijdelijk afzetten van je firewall hiervoor een oplossing kon zijn. Dit bleek gelukkig het probleem voor mij op te lossen en kon ik weer verder.

Bij het openen van mijn project merkte ik dat mijn systeem, het gemiddelde kleur van alle pixels nemen, niet meer werkte. Dit komt waarschijnlijk door de update. Na lang debuggen en onderzoeken is het me helaas niet gelukt om dit werkende te krijgen.

Ik begon lichtjes te panikeren aangezien ik weinig progressie maakte. De progressie die werd gemaakt werd dan weer verloren door de update.


Ik zag dit wel als een kans. Het updaten van Unity. Ik deed wat ik al lang had moeten doen. I killed my darling. Ik zat muurvast en ging mezelf in de voet schieten als ik hier verder op focuste. Het idee veranderde niet in mijn hoofd en dit zou me tegen werken.

Ik begon een nieuw project met dezelfde basis regels. De speler kon geen kleur aanraken en kan zijn/haar visie veranderen om het spel te beïnvloeden. Alleen zal het nu niet meer in de vorm van puzzels zijn maar meer als een 'speedrun'-, 'muscle memory'- game. Ik merkte bij mijn vorige concept dat ik met teveel focuste op de look & feel. Uiteraard is dit niet onbelangrijk maar toch leek mij unieke functies interessanter voor een Expert Creative Technology.

Ik ga vanaf nu dus voor een arcade, muscle memory game. Die de speler op een andere manier uitdaagt. Een clean look & feel die me niet afleidt van mijn doelen EN uiteraard werkende mechanics.


# Week 3

## Maandag

Het was zover. Tijd om grotendeels te herbeginnen. In plaats van dat dit me angstig maakte, gaf het me veel motivatie. Ik had er weer zin in. Ik wist dat ik dit project terug moest oppikken en deze aanpassing gaf me die motivatie.

Ik begon nu met goed onderzoek te doen vóór ik iets besliste, om te voorkomen dezelfde fouten te maken. Beginnende met uiteraard, de blending modes etc. Voor dit soort toepassingen (helderheid, blurry, color grading, ...) werd de URP aangeraden. (Universal Rendering Pipeline). Deze was beschikbaar als template voor je project in de nieuwere editors van Unity.

Ik besloot hiervoor te kiezen. Ik kreeg binnen het uur mijn eerste filter, het 'licht doven', werkende. Met de juiste Unity-versie en de juiste Rendering Pipeline lukte het me dan toch om een proof of concept te maken.

Ik was enorm gemotiveerd en voegde meteen de andere basis mechanics toe. Player controls, het niet mogen aanraken van kleuren en ik voegde nog nieuwe sprites toe zoals 'spikes'. Deze moeten ook worden ontweken en zorgen voor meerdere mogelijkheden met filters.


## Dinsdag

Na veel progressie te maken op maandag en vol motivatie, ging ik terug volop aan de slag. Ik voegde een 2e filter toe. Het wazig maken van je scherm. Dit zorgt voor nog meer unieke controls. De 'spikes' zijn opeens niet meer 'scherp' door het wazige scherm en kunnen dus aangeraakt worden zolang het scherm wazig is. Ik voegde deze mechanic toe en de detectie ervan.

Ik had nu 2 werkende filters en een idee voor clean look. Courier New, vierkantige wereld, simpel color palette. Ik besloot mijn eerste level te gaan ontwerpen met deze toevoegingen. Ik koos ervoor om te beginnen met een tutorial level. Dit maakt alles duidelijk aan de speler en zou ook voor mezelf duidelijkheid scheppen. Dit was een enorm succes vond ik zelf. Het begon echt op een game te lijken en was leuk om te spelen.

Ik speelde 's avonds nog wat verder met level design en maakte een begin van een eerste niet-tutorial level. Ik voegde nog een kleine demo van een startscherm toe.

## Woensdag

Dit was voor mij terug een stressvolle dag. Het was terug tijd voor feedback. Ik was enorm benieuwd maar ook angstig om mijn keuzes voor te leggen. Het laat veranderen van idee, andere look and feel, ander basis concept. Het was een onzekerheid. Al snel werd duidelijk dat ik de juiste keuze had gemaakt. Wouter was akkoord met het veranderen van concept wanneer je muurvast zit. Ik kon ook veel meer laten zien dan ik voorheen kon, door de snelle progressie en veel motivatie. Het idee was al duidelijk maar nu werd de toepassing ervan ook duidelijk. De tutorial kon een goed beeld scheppen van hoe de game er kon gaan uitzien.

**_Er werden nog enkele opmerkingen/tips meegegeven:_**

- Ik werkte nu niet meer met tilemapping, aangezien dit me de vorige keer in de problemen heeft gebracht. Het werd me aangeraden dit toch nog een kans te geven of eventueel een alternatief te vinden.

- Sound. Ik had nog 0 sound. Dit is een belangrijk element van een game en dus zeker een must-have voor mijn project.

- De game lijkt qua basis mechanics op geometry dash. Veel games hebben deze stijl. Veel van die games maken gebruik van particle effects etc. Het werd mij aangeraden hier ook onderzoek naar te doen en deze eventueel toe te passen.

- Het was voor mij nu enorm belangrijk om mijn doelen te beschrijven. Dit zou structuur brengen in mijn nieuwe project en zorgen dat ik niks over het hoofd zie.

- Tenslotte waren er nog enkele tips ivm de blog en mijn onderzoek.


**_Ik besloot dus zoals gevraagd mijn **doelen** goed op te lijsten:_**

- Ik wou minimum 3 volledige levels hebben uitgewerkt, deze worden uiteraard moeilijker naarmate de speler progressie maakt in de game.

- Ik heb nu 2 filters, ik had er graag minimum 3. Ook was er nu geen reden om de wazige filter af te zetten, hier wil ik iets op vinden.

- Ik wil ook een power-up toevoegen. De game gaat sneller en sneller wat het moeilijker maakt. Ik wil dat de speler de optie heeft om te tijd te vertragen, dit sluit mooi aan bij het concept rondom het manipuleren van de omgeving en kan tactisch worden ingezet. Hiervoor zal een cooldown moeten worden voorzien.

- Ik wil een simpele, duidelijke UI hebben met een interessant startscherm. Ik had op het startscherm graag een video van de game zelf.
De UI moet overzichtelijk zijn en het mogelijk maken een level te kiezen etc.

- Ik wil particle effects toevoegen. Bij het doodgaan van de speler, op de blokken die moeten ontweken worden en eventueel op het einde van een level

- Op mobile wil ik de verschillende filters oproepen op een originele manier, liefst met gebruik van gestures.

- Tenslotte had ik aan de hand van WebGL de game graag op een website gezet.

## Donderdag

Op donderdag werd er onderzoek gedaan naar UI. Ik wil deze ook graag zo simpel mogelijk houden. De look&feel van de game is dan ook simplistisch. Ik had hier al ervaring mee dankzij mijn bachelor proef dus veel onderzoek diende er niet te gebeuren. Ik maakte enkele werkende tests en besloot de UI later af te werken wanneer elke optie in de UI beschikbaar is.

Verder werd er verder gewerkt aan level design. Ik heb de tilemapping techniek geprobeerd maar deze werkte weer niet met het testen of er al dan niet kleur aanwezig is. Dus ik besloot om met sprites te werken maar wel met een grid binnen Unity. Op die manier blijven de afstand voor sprongen etc gelijk. 

Voor de rest werd er hier en daar nog wat aanpassing gedaan maar geen grote toevoegingen.

## Vrijdag

Vrijdag heb ik me gefocust op animaties van mijn karakter/kubus. Het is en blijft een kubus, dus veel valt er niet aan te passen. Waar ik wel in geïnteresseerd was en hier ook naar werd gehint op consult, was het gebruik maken van een particle system. Een particle system maakt het mogelijk om kleine particles te genereren en hier kunnen leuke animaties uit komen.

Ik besloot om mijn karakter visueel te laten stuk gaan wanneer de kubus sterft. Ik deed onderzoek naar particle system en implementeerde dit in mijn game. Het karakter word niet meer gerenderd als hij sterft een in de plaats van het karakter wordt op de laatste positie een particle burst geactiveerd. Dit creëert de illusie dat de kubus gebroken is in allerlei kleinere stukken.

Het heeft me veel tijd gekost om met de instellingen van de particles te spelen. Ik wou dat het klopte en er niet onnatuurlijk uitzag. Na veel tweaken van o.a gravity, velocity etc, is het me gelukt om een realistisch beeld te krijgen van brokstukken.

Hier ben ik zelf zeer tevreden over.

## Zaterdag

Zaterdag realiseerde ik me dat ik iets over het hoofd had gezien. Het plaatsen van mijn project op github. Ik had nog nooit eerder een Unity project op github geplaatst. 

Ik heb een tutorial gevolgd die het mogelijk maakt te pushen naar github via de Terminal, met de juiste .gitignore voor Unity.

[Tutorial Github Unity](https://unityatscale.com/unity-version-control-guide/how-to-setup-unity-project-on-github/)

Verder werden er nog aanpassingen gedaan aan de blur filter. Ik had als feedback gekregen dat deze nog niet 'wazig' genoeg was. Na wat spelen merkte ik dat "Bokeh", het simuleren van een camera lens, meer wazigheid kon bieden dan de "Gaussian blur". Jammer genoeg blijft er wel een limiet zitten op hoe wazig het kan worden. Dit limiet heb ik bereikt. 

## Maandag

Vandaag voegde ik een laatste nieuwe mechanic toe. De slow-motion mechanic. Ik wou het concept van je speelveld manipuleren nog iets breder maken, dit was ook 1 van mijn vooropgestelde doelen. Niet enkel het manipuleren van het zicht maar ook van de tijd. Deze mechanic mocht echter niet misbruikt worden, dus besloot ik er een cooldown op te steken. Op die manier kan de speler de tijd maar om de x aantal seconden vertragen.

Dit werd ook toegevoegd aan de tutorial zodat de speler leert hoe hij/zij met deze mechanic aan de slag kan. Het tutorial level werd dus eigenlijk afgewerkt.

Verder werd het eerste level volledig afgewerkt. Ik heb me hierbij voornamelijk gefocust op de leercurve. Het is niet de bedoeling dat de speler het level in 1 keer uitspeelt. Ik hou van het concept om dingen van buiten te leren. Al spelend dient de speler het level te leren en zo te onthouden wat er aankomt, op die manier maak je telkens meer en meer progressie binnen het level terwijl je muscle-memory creëert. Ik wou het eerste level natuurlijk niet te moeilijk maken dus deze is relatief snel te leren.

Ik besliste ook dat de speler enkel de andere levels kan spelen door de voorafgaande levels te voltooien. Dit zorgt voor een gevoel van progressie en een doel om naar te streven, namelijk alle levels te voltooien.

Nu ik een afgewerkte tutorial en eerste level had werd het ook tijd om de UI 90% af te werken. Enige toevoeging die ik nog wil zien is een loopende video van de game op de achtergrond van de UI. Om de speler zo warm te krijgen voor het spel.

Ik voegde ook het 'unlock-systeem' toe. De speler kan nu enkel levels selecteren op basis van welke hij/zij al heeft voltooid.

Last but not least, werd er voor elk level een achtergrond lied gekozen en werden er geluidseffecten toegevoegd bij bv. het springen en sterven van de speler. Dit heeft me ook een nieuw doel gegeven. Een optie om zowel SFX als muziek volume te kunnen bepalen.
 
Tenslotte wilde ik deze aanpassing testen op Mobile. Dit lukt niet omdat de build constant failed. Ik probeer dit uiteraard op te lossen maar het is me nog niet gelukt.


## Dinsdag

De build bleef falen omdat er een fout was met libil2cpp. Eenmaal ik deze folder verwijderde kon ik wel opnieuw een build doen. Er werd gewerkt aan de controls voor op mobile. Ik koos hierbij voor swipe-gestures ipv de button triggers op desktop. Dit was niet altijd even simpel maar ik ben er toch in geslaagd. Er werd voornamelijk veel geplay-test en aangepast. Kleine bugs werden eruit gehaald en de ervaring iets verbeterd hierdoor. Ook werden de laatste 2 levels gemaakt en toegevoegd, telkens iets moeilijker dan de vorige

'S avonds bereidde ik me voor op de pitch van morgen.


## Woensdag

In de ochtend werd WebGL onderzocht. Ik installeerde de WebGL build support. Volgde een tutorial (te vinden onder technology research) van Unity zelf om dit te bereiken. Ik koos ervoor om de game online te zetten via een platform die dit mogelijk maakt. Zo kan de jury mijn game ook uit testen.

Verder werd de pitch nog meer voorbereid. Er werden slides gemaakt en geoefend op de pitch zelf.

In de namiddag werd er goeie feedback ontvangen over de pitch.

- Bronvermelding was erg belangrijk, die was nu nog niet aanwezig

- Er moet een live-demo worden gegeven van alle 3 mijn eindresultaten (WebGL, Desktop, Mobile) zodat alles duidelijk word. Idealiter kan de game ook gespeeld worden door de jury.

- Ook tutorials die gebruikt werden mogen worden vermeld.

In de namiddag werden alle laatste foutjes in de game opgelost. Er werd een showcase video gemaakt die uitlegt in trailervorm wat de game is en hoe die wordt gespeeld. Met de originele background-muziek van ingame en een snel gevoel zoals de game zelf.

Tenslotte werden de pitch slides aangepast waar nodig en verder geoefend voor de pitch van morgen.