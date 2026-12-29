Mini game school assignmnet - Guess Number

Javaskript
Minneslådor(variabler)
SecretNumber
Mathfloor(math.random() * 10) + 1
Attepts 
score

Koppla samman HTML och JS
Hämta knappen och input-fältet med HTML och JS
document.GetelementById(guess-btn")

Lyssna på klicket med och koppla guessknappen med denna
guessBtn.addEvenrListner("click"checkGuess)

testa att klicket registrerar
(console.log)

Spellogik
let = randomnummer 1-10
let = attepts (3)
let = score

inner.text 
Uppdatera text på sidan efter varje klick

-1 efter varje attempt, "game over" vid 0
+1 om "rätt" 0 om "fel"
3 försök sedan kunna skicka score med API

if/else 
endast siffror 1-10 tillåtna, som ska jämfras med hemliga/random talet

math.floor(mathrandom()*10) +1?
------------------------------------------------
HTML
Input för spelarens gissning
<input type="number" id <guess-input">

"gissa" knapp till ex, behövs ID på flera ställen
<button id="guess-gtn">Guess </button>

Text element för feedback
<p id=result-msg> 
  <p id=attempts-msg> 
    <p id=score-msg> 


namnfält och API (för att skicka resultat/score)

Class?



