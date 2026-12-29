# Receptbok

A recipe book for Android, in English and Swedish. (The name is Swedish for "recipe book".) It imports recipes from links, text and photos, scales the servings and shows baking recipes in grams. Your recipes are stored on your phone and work offline. The app is free, with no account, no ads and no server of its own.

[På svenska](#på-svenska)

<p>
  <img src="screenshots/recipe.png" width="250" alt="A sponge cake recipe with servings, units and ingredients to tick off">
  <img src="screenshots/grams.png" width="250" alt="The same recipe with the ingredients in grams">
  <img src="screenshots/meal-plan.png" width="250" alt="The meal plan for week 11">
</p>

## Install

1. Download [receptbok.apk](https://github.com/Menturan/receptbok-app/releases/latest/download/receptbok.apk) on your phone. You need Android 8 or later.
2. Open the file. The first time, Android asks whether your browser may install apps.

The app is not on Google Play. When there is a new version, it says so at the top of the recipe list and you update from inside the app.

## Adding recipes

Paste a link or some text, or share it to Receptbok from your browser, Keep or any other app. You can also type a recipe in yourself. You always get to review what the app has read before it is saved.

The app reads most recipe sites and clearly laid out text on its own. Messy text and photos need an AI, which you choose under Settings:

- Log in to OpenRouter to use free models. They have a daily limit and may use what you send for training.
- Use your own key for Gemini, Claude, OpenAI, OpenRouter or another service that follows OpenAI's format. Paid models read recipes much better than free ones.

You can photograph up to four pages of a recipe, printed or handwritten. Always check the amounts against the original, especially with handwriting.

## Cooking and planning

Choose the number of servings and whether to see original, metric or US units. Baking recipes can be shown in grams, using weights from the Swedish Food Agency and USDA. If an ingredient is missing, you can add its weight yourself. Ingredients and steps can be ticked off, and the ticks clear after 12 hours.

You can search by name, tag or ingredient. The meal plan covers a week at a time and takes both recipes and your own text, such as "leftovers". A recipe can be shared as plain text, and anyone who has Receptbok can save that text as a recipe.

Recipes are never translated, whichever language the app is in.

## Syncing between phones

Sync uses a folder in your own Google Drive. The app can only see files it has created there itself. With Drive connected, it also saves backups of your recipes, at most once a week.

Sync is still being tested and only works for Google accounts I have added. Everyone else gets an error from Google when they try to connect. The rest of the app works as usual, but the recipe photos are then only on your phone.

## What the app sends

- To the website, when you import a link.
- To the AI service you have chosen: the recipe text or photos, when something needs to be read.
- To your Google Drive, if you have connected it.
- To GitHub: a check for the latest version when the app opens, at most every 30 minutes. It contains nothing about you or your recipes.

Your AI key is only saved on your phone.

## About this repository

This is where the finished versions are published, and where the app updates itself from. The source code is not public. The page in the `ai` folder sends you back to the app after you log in to OpenRouter. It stores nothing.

Found a bug? [Open an issue](https://github.com/Menturan/receptbok-app/issues), in English or Swedish, and describe what you did. The version number helps too. You find it in Android's settings under Apps, Receptbok.

## På svenska

Receptbok är en gratis receptbok för Android 8 och senare, på svenska och engelska. Den hämtar recept från länkar, text och foton, räknar om portionerna, växlar mellan metriska och amerikanska mått och visar bakrecept i gram. Det finns också en matsedel för veckan. Recepten ligger i telefonen och översätts aldrig.

[Ladda ner receptbok.apk](https://github.com/Menturan/receptbok-app/releases/latest/download/receptbok.apk) i telefonen och öppna filen. Android frågar om webbläsaren får installera appar.

De flesta receptsajter går bra utan AI. Röriga texter och foton kräver en: logga in hos OpenRouter för gratis modeller, som kan få använda det du skickar för träning, eller lägg in en egen nyckel.

Synken genom Google Drive är under test och fungerar bara för konton som jag har lagt till. Källkoden är inte publicerad.
