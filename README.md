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
--------------------------------------------------

1 JavaScript
let = secretnumber (vinnarnumret)
let = attempt (antal försök 3 st)
let = score (poäng börjar på 0, vid rätt 10, vid fel 0)
Game over function, skicka score till API
document.getElementById() hämtar från HTML JS x HTML s. 68
OBS! Varje HTML unikt ID "..." i index.html!

2 addEventListener("click" ...)
Till gissningsknappen
Testa att knapparna funkar console.log()
3 Skapa en function t.ex. som gör följande:
Läser av spelarens gissning (MD conditionals)
Kontrollerar att gissningen är giltig (1–10) och att spelet inte redan är slut (JS2 s. 14–17)
Jämför gissning med vinnartalet =
Rätt gissat, uppdatera poäng +1, visa vinstmeddelande "Correct!" .innerText
Fel gissat = 0 poäng, "Wrong!"
Minska attempt med 1 (attempt--)
Vid 0 försök kvar "Game over"


3 JS2 s. 21, Refresher s. 8
FUNCTION function, hur man definierar en funktion med {}
LÄSA AV SPELARENS GISSNING MDN numberguessing dan 26s s. 14 .value läsa fält Number() omvandla text till siffra
KONTROLLERA SPELET SLUT Game states?
KONTROLLERA GISSNING JS2 s. 8–9, 12 dan 26s 14 if, &&
JÄMFÖR GISSNING s. 14–17 JS2 dan 26s s. 11 Villkor = if, else if, else, ===
UPPDATERA POÄNG MINSKA FÖRSÖK JS1 s. 23–24 Refresher s. 5–6 += öka -- minska med ett
VISA MEDDELANDE PÅ SKÄRMEN JS X HTML s. 6 dan 26s s. 11 .innerText .innerHTML

namnfält och API (för att skicka resultat/score)

Class?



