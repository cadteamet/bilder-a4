# Bilder på A4

Skriv ut flera bilder på ett A4, där varje bild får exakt det mått du anger i mm.

**Öppna verktyget:** https://cadteamet.github.io/bilder-a4/

## Så använder du det

1. Lägg in bilderna. På dator kan du även dra in eller klistra in.
2. Ange bredd eller höjd i mm, så räknas den andra ut. Fyll i båda om du vill ha ett exakt format.
3. Ange antal om du vill ha flera kopior av en bild.
4. Kontrollera förhandsvisningen och ladda ner PDF:en.
5. Skriv ut i "Verklig storlek" eller 100 %, inte "Anpassa till sida".
6. Mät kontrollinjen längst ner på arket. Är den 50 mm stämmer måtten.

## Funktioner

- Placerar bilderna så tätt som möjligt, eller radvis i den ordning du väljer
- Ändra ordning genom att dra i listan eller direkt på arket
- Samma mått på alla bilder med ett klick
- Beskär, visa hela eller sträck när formatet inte passar bilden
- Skärlinjer, marginal, mellanrum och liggande A4
- Varnar för låg upplösning och när allt inte får plats

## Integritet

Allt körs i webbläsaren och inga bilder laddas upp. Bilderna sparas lokalt i din webbläsare tills du tar bort dem med "Ta bort alla bilder".

## Teknik

Hela verktyget är en enda fil, `index.html`. Den gör inga externa anrop och fungerar även nedladdad, utan internet.

PDF:en skapas med [jsPDF](https://github.com/parallax/jsPDF) 4.2.1 (MIT-licens), som ligger inbakad i filen.
