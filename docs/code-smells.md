# Code smells i ReceiptHelper

## Före
1. Code smell: Oklara namn (enbokstavsnamn)
   Var: Rad 7 (parametrarna n, s, b, t, e, x) och rad 9, 26, 31, 38 och 55 (lokala variablerna r, m, p, d, f)
   Åtgärd: Byta till beskrivande namn med editorns Rename, till exempel s → seconds, t → customerType och x → sendEmail, så att koden går att förstå utan att man behöver gissa vad varje bokstav betyder[cite: 5, 6, 8].

2. Code smell: Magiska tal
   Var: Rad 26–29 (60), rad 31–34 (10, 2.5m, 250), rad 39–49 (1, 2, 3) samt rad 41, 45 och 49 (0.1m, 0.2m, 0.5m)
   Åtgärd: Bryta ut betydelsebärande tal till namngivna konstanter (till exempel sekunder per minut och rabattsatser), och ersätta magiska siffror för kundtyp med en CustomerType-enum[cite: 7, 8].

3. Code smell: Lång metod med för många ansvarsområden (Long Method)
   Var: Rad 7–69 (hela metoden Make hanterar hälsning, tid, pris, rabatt, beloppsformatering och e-postrad i ett enda block)
   Åtgärd: Extrahera små privata hjälpmetoder med Extract Method för hälsning, påbörjade minuter, rabatt, e-postrad och beloppsformatering så att Make blir kort (under 30 rader) och lättläst[cite: 7, 8].

4. Code smell: Duplicerad kod (Duplicate Code)
   Var: Rad 37, 53 och 56 (samma strängformatering av belopp med ToString("0.00", CultureInfo.InvariantCulture).Replace('.', ',') + " kr") samt rad 31–35 (egen prisberäkning som redan finns i PriceCalculator)
   Åtgärd: Extrahera en gemensam hjälpmetod för beloppsformatering och ersätta den lokala prisberäkningen med PriceCalculator.Calculate(seconds)[cite: 7, 8].

5. Code smell: Djupt nästlade villkor (Nested Conditionals)
   Var: Rad 10–24 (nästlad if/else för n och n.Length > 0) och rad 57–67 (nästlad if för x och e)
   Åtgärd: Förenkla villkoren när metoderna bryts ut, till exempel genom tidiga returer eller tydligare villkorsuttryck[cite: 7, 8].

6. Code smell: För många parametrar (Long Parameter List)
   Var: Rad 7 (sex parametrar i Make: string? n, int s, int b, int t, string? e, bool x)
   Åtgärd: Vid behov samla parametrarna i en egen klass eller record (till exempel ReceiptBuilder med Build-metod) för att minska parameterlistan[cite: 7, 8].

7. Code smell: Primitiv besatthet (Primitive Obsession)
   Var: Rad 7 och rad 39–49 (kundtypen representeras som heltalen 0–3 i int t i stället för en domäntyp)
   Åtgärd: Införa enum CustomerType med Regular, Student, Pensioner och Staff och uppdatera parametern och testerna därefter[cite: 7, 8].

## Efter
Vad blev bättre: Variabler, parametrar och konstanter har tydliga namn, prisberäkningen återanvänder PriceCalculator, kundtypen är en enum, beloppsformatering är samlad på ett ställe och Make är uppdelad i mindre privata metoder med gröna characterization tests hela vägen[cite: 6, 7].
Vad återstår: Strängsammansättningen med + och \n kan på sikt bli ännu tydligare, och e-postvalideringen (e.Contains("@")) är enkel men bevarad för att inte ändra befintligt beteende[cite: 8].
En sak jag medvetet lät vara, och varför: Jag behöll den befintliga e-postkontrollen med Contains("@") och den exakta radformateringen i kvittotexten så att alla befintliga characterization tests fortsätter vara gröna utan oavsiktliga beteendeförändringar[cite: 6, 8].