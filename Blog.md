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

