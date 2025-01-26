# De Score van de Weather Planner van DEPT
***
![image](https://github.com/user-attachments/assets/06fba88d-0b85-4125-be22-959034d738a5)

## #1 Lighthouse Test
Ik heb een redelijk positieve uitslag gekregen van de lighthouse test ( zie screenshot hier boven ).

### Dit waren enkele plus punten:
1. Properly sized images, de afbeeldingen hadden de juiste size per scherm.
2. Has a <meta name="viewport"> tag with width or initial-scale, dit optimaliseert de pagina niet alleen voor mobiele schermformaten, maar voorkomt ook een vertraging van 300 milliseconden bij gebruikersinvoer.

_Accessibility punten;_
1. Interactive controls are keyboard focusable, dit houdt in dat alle buttons of invoervelden in de pagina makkelijk te navigeren zijn met enkel de toetsenbord.
2. The page has a logical tab order, dit houdt in dat als je met de 'tab' knop navigeert door te pagina dat alle knoppen een logische volgorde hebben op basis van hoe de pagina er uit ziet.
3. Visual order on the page follows DOM order, betekent dat de volgorde waarin elementen visueel op de pagina verschijnen overeenkomt met de volgorde waarin ze in de HTML (DOM-structuur) staan. Dit is belangrijk voor toegankelijkheid en gebruikerservaring.

### Dit waren enkele min punten:
1. Reduce unused CSS, hier wordt aangegeven dat ik de aantal onnodige css code nog weg kan laten, dus er zijn codes die niet gebruikt worden of niet nodig zijn binnen de stylesheet.
2. Eliminate render-blocking resources, dt betekend dat je ervoor moet zorgen dat bepaalde bestanden (zoals CSS- en JavaScript-bestanden) de weergave van je website niet onnodig vertragen.

## #2 Handmatige Test
* Het navigeren met de tab knop werkt heel goed, elke tab is in een logische orde. 
* Als je op de activiteit drukt krijg je een pop up en ook hier kan je makkelijk en goed navigeren over de sluit knop en de view more knop.