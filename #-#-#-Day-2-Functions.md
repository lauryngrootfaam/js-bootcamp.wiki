Dag twee ging over functions en higher-order functions. Een function is een JavaScript-procedure, namelijk een set van instructies die een taak uitvoert of een value berekent.  Functies zorgen ervoor dat je programma korter wordt, beter gestructureerd, en in onderdelen herbruikbaar.

## The the third chapter of the Eloquent JavaScript book.
Je kan een functie definiëren: je functie krijgt een naam (waar later verwezen kan worden) en je geeft de functies parameters mee. Elke functie begint met het sleutelwoord (keywoord) “functions”. In het lichaam(body) van de functies staan de statements die de functie gaat uitvoeren wanneer de functie wordt aangeroepen. Een “return” statement bepaald of de waarde die er in de functie ontstaat terugkomt.
Je hebt local scopes en global scopes. Local scopes kunnen alleen “local” gebruikt worden. Als je bijvoorbeeld een functie hebt waarin je een variabele (let) aanmaakt kan je die variabele alleen gebruiken in die functie. Maar als je die variabele aanmaakt buiten een functie (global scope) kan je het overal weer aanroepen (dus ook binnen een functie). Een local scope overschrijft een global scope.

## Video: 5.1: Function Basics - p5.js Tutorial
-	The calling ellipse is een standaard ps5 calling, dus je hoeft niet een functie te definiëren om het te gebruiken.
-	Voor de functie setup geld ook dat ps5 het (her)kent en weet wanneer hij de functie moet uitvoeren bijvoorbeeld als de pagina aan het laden is.
-	Je hebt twee soorten functies; modularity en Reusubility.
-	Modularity is het opdelen van verschillende onderdelen in verschillende functies
-	Reusability is het vaker kunnen gebruiken van een functie en de bijhorende code.

## Video: Modern JavaScript Tutorial #4 – Functions
-	Belangrijk iets om te onthouden is dat als je een expression functie aanmaakt dat je dan niet vergeet het af te sluiten met het teken: ; .
-	(mijn eigen)Voorbeeld van een expression function : const myName = function(){};
-	Hoisting in javascript : 
	Bij een functie decloration: het maakt niet uit waar je de functie neerzet het wordt uiteindelijk door javascript zelf naar de top van de file gehost. Waardoor je de functie in je document eerder kan callen dan je de functie gedefinieerd is.
	Bij een expression functie: werkt dit niet zo en is het dus wel van belang dat je eerst de functie heb gedefinieerd en dan pas de functie aanroept. Dit wordt dus niet door javascript gehoist
-	Arrow function (nieuwere manier van het schrijven van code (ook wat simpeler/korter stuk code)).
-	Bij een arrow functie als je maar 1 parameter hebt kan je de parameterhaken weglaten.
-	Methodes 

## Slides
 
A higher-order function takes a function as an argument. Or returns a function as a result of invoking it.
 
