# Utvärdering av AI-verktygen (labb v.49)

*Fylls i under labben, en rad i taget. Det här är det ni visar vid avcheckningen. Tre sätt att använda en språkmodell i flödet: den granskar, den skriver tester, den förklarar ett rött jobb. För vart och ett: vad gjorde den, och var hade den fel eller kunde inte veta?*

**Träff** = rätt och värt att åtgärda · **Miss** = fel, eller rätt men oviktigt · **Oavgjord** = kräver något modellen inte kan se (resten av repot, databasen, era beslut): en människa måste avgöra.

## 1. Granskningen

Workflowen ai-review.yml finns på main. Båda PR:arna har fått automatiska kommentarer, men API-nyckeln gav fel 401. Jag har kontaktat Jonatan om detta.

| PR | Punkt ur kommentaren (kort) | Träff / miss / oavgjord | Varför |
|---|---|---|---|
| A · Redigera anteckningar | API-fel 401 | Ej bedömd | Modellen kunde inte granska koden. |
| B · Total och sortering | API-fel 401 | Ej bedömd | Modellen kunde inte granska koden. |

PR A: https://github.com/Osman20108/utpost-ai-osman/pull/1

PR B: https://github.com/Osman20108/utpost-ai-osman/pull/2

**Egen granskning av PR A:**

- API:et kontrollerar att användaren är inloggad, men inte att användaren äger turen.
- v-html kan visa osäker HTML från användarens anteckningar.
- Klienten kontrollerar inte om anropet lyckades innan den visar Sparat.

**Egen granskning av PR B:**

- sort() ändrar den ursprungliga listan.
- Den klickbara tabellrubriken saknar tangentbordsstöd.
- Totalen omvandlas till kilometer två gånger.

**Det vi hittade i PR B som modellen inte tog upp:**

Vid egen granskning hittade jag ett enhetsfel. Funktionen formatKm förväntar sig meter, men totalKm innehåller redan kilometer. Till exempel visas 10 000 meter som 0 km i stället för 10 km.

Jag behöver fortfarande kontrollera om modellen hittar samma fel när API-nyckeln fungerar.

## 2. Testgenereringen

| | Antal tester | Gröna | Röda |
|---|---|---|---|
| Skrivna ur koden (`duration.ai.test.ts`) | Väntar | – | – |
| Skrivna ur specen (`duration.spec.test.ts`), före lagningen | Väntar | – | – |
| Skrivna ur specen, efter lagningen | Väntar | – | – |

De två befintliga testerna i duration.test.ts kördes och båda blev gröna. Dessa är inte AI-genererade tester.

**Ett test som var rött av rätt skäl, och vad som var fel i koden:**

Vid egen jämförelse mellan koden och specen hittade jag två fel:

- En tur på exakt 15 km ska få 30 minuters paus. Koden lägger bara till pausen när turen är längre än 15 km.
- Gångtiden ska alltid avrundas uppåt till närmaste kvart. Koden använder Math.round i stället för Math.ceil.

AI-genererade tester behöver fortfarande köras för att bekräfta detta.

**Ett genererat test vi strök eller skrev om, och varför:**

Väntar på fungerande API-nyckel.

## 3. Felanalysen

| | |
|---|---|
| Jobbet som blev rött | Image |
| Modellens förklaring, i en mening | Väntar på fungerande API-nyckel. |
| Stämde den? | Kan inte bedömas ännu. |
| Det vi behövde veta som inte stod i loggen | Om problemet var tillfälligt och om en ny körning skulle lyckas. |

**Egen felanalys:**

Jobbet Image blev rött vid docker/setup-buildx-action. Docker-registret svarade med 429 Too Many Requests. Loggen visar ett problem med att hämta en Docker-image, inte ett bekräftat fel i applikationens kod.

Felloggen har sparats och innehåller 213 rader från CI-körningen.

CI-körning: https://github.com/Osman20108/utpost-ai-osman/actions/runs/49905429002

## Duellen

| Vårt planterade fel (en mening) | Hittade granskaren det? | Hittade motståndarparet det? |
|---|---|---|
| Ej genomförd | – | – |

**Varför hittade, eller missade, modellen det?**

Duellen är frivillig och har inte genomförts.