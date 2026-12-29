# Receptbok

En receptbok för Android, på svenska och engelska. Den hämtar recept från länkar, text och foton, räknar om portionerna och visar bakrecept i gram. Recepten ligger i telefonen och går att läsa utan nät. Appen är gratis och har varken konto, reklam eller egen server.

[In English](#in-english)

<p>
  <img src="bilder/recept.png" width="250" alt="Receptet Mormors köttbullar med portioner, mått och ingredienser att bocka av">
  <img src="bilder/gram.png" width="250" alt="En sockerkaka med ingredienserna i gram">
  <img src="bilder/matsedel.png" width="250" alt="Matsedeln för vecka 11 med rätter på flera av dagarna">
</p>

## Installera

1. Ladda ner [receptbok.apk](https://github.com/Menturan/receptbok-app/releases/latest/download/receptbok.apk) i telefonen. Du behöver Android 8 eller senare.
2. Öppna filen. Första gången frågar Android om webbläsaren får installera appar.

Appen finns inte på Google Play. När det kommer en ny version står det överst i receptlistan, och du uppdaterar inifrån appen.

## Lägga in recept

Klistra in en länk eller en text, eller dela den till Receptbok från webbläsaren, Keep eller någon annan app. Du kan också skriva in receptet själv. Allt som appen har tolkat får du granska innan det sparas.

De flesta receptsajter och tydligt uppställda texter klarar appen på egen hand. Röriga texter och foton behöver en AI, och den väljer du själv under Inställningar:

- Logga in hos OpenRouter, så används gratis modeller. De har en gräns per dag och kan få använda det du skickar för träning.
- Använd en egen nyckel till Gemini, Claude, OpenAI, OpenRouter eller en annan tjänst med OpenAI:s format. Betalda modeller tolkar mycket bättre än gratis.

Du kan fota upp till fyra sidor av ett recept, tryckt eller handskrivet. Jämför alltid mängderna med originalet, särskilt vid handstil.

## Laga och planera

Välj antal portioner och om måtten ska vara som i originalet, metriska eller amerikanska. Bakrecept kan visas i gram, med vikter från Livsmedelsverket och USDA. Saknas en ingrediens lägger du in vikten själv. Ingredienser och steg går att bocka av, och bockarna försvinner efter 12 timmar.

Sök på namn, tagg eller ingrediens. I matsedeln lägger du recept eller egen text, till exempel "rester", på veckans dagar. Ett recept går att dela som vanlig text, och den som har Receptbok kan spara texten som ett recept.

## Synk mellan telefoner

Synken går genom en mapp på din egen Google Drive. Appen kommer bara åt filer som den själv har skapat där. När Drive är anslutet sparas också säkerhetskopior av recepten, högst en i veckan.

Synken är fortfarande under test och fungerar bara för Google-konton som jag har lagt till. Alla andra får ett felmeddelande från Google när de försöker ansluta. Resten av appen fungerar som vanligt, men då finns receptens bilder bara i telefonen.

## Vad appen skickar

- Till webbplatsen, när du importerar en länk.
- Till den AI-tjänst du har valt: recepttexten eller fotona, när något ska tolkas.
- Till din Google Drive, om du har anslutit den.
- Till GitHub: en fråga om senaste versionen när appen öppnas, högst var trettionde minut. Den innehåller inget om dig eller dina recept.

AI-nyckeln sparas bara i telefonen.

## Om det här repot

Här ligger de färdiga versionerna, som appen också uppdaterar sig från. Källkoden är inte publicerad. Sidan i mappen `ai` skickar dig tillbaka till appen efter inloggningen hos OpenRouter och sparar ingenting.

Har du hittat ett fel? [Skriv ett ärende](https://github.com/Menturan/receptbok-app/issues) och berätta vad du gjorde. Ta gärna med versionen, som står i Androids inställningar under Appar, Receptbok.

## In English

Receptbok is a free recipe book for Android 8 and later, in Swedish and English. It imports recipes from links, text and photos, scales portions, converts between metric and US units and shows baking recipes in grams. It also has a weekly meal plan. Recipes are stored on your phone and are never translated.

[Download receptbok.apk](https://github.com/Menturan/receptbok-app/releases/latest/download/receptbok.apk) on your phone and open it. Android will ask whether your browser may install apps.

Most recipe sites work without AI. Messy text and photos need one: log in to OpenRouter for free models, which may use what you send for training, or add your own API key.

Sync through Google Drive is still being tested and only works for accounts I have added. The source code is not published.
