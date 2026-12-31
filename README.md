# Receptbok

A recipe book for Android, in English and Swedish. (The name is Swedish for "recipe book".) Share a page from a recipe site to the app and you get the recipe without the rest of the page. You can then scale the servings, see baking recipes in grams, plan the week and turn it into a shopping list, or send the recipe on to someone else. Your recipes are stored on your phone and work offline. The app is free, with no account, no ads and no server of its own.

[På svenska](#på-svenska)

<p>
  <img src="screenshots/recipe.png" width="250" alt="A sponge cake recipe with servings, units and ingredients to tick off">
  <img src="screenshots/meal-plan.png" width="250" alt="The meal plan for week 11, with three recipes and leftovers">
  <img src="screenshots/shopping.png" width="250" alt="A shopping list with amounts, where onions and butter are ticked off">
</p>

## Install

1. Download [receptbok.apk](https://github.com/Menturan/receptbok-app/releases/latest/download/receptbok.apk) on your phone. You need Android 8 or later.
2. Open the file. The first time, Android asks whether your browser may install apps.

The app is not on Google Play. When there is a new version, it says so at the top of the recipe list and you update from inside the app.

## Import from recipe sites

Found a recipe in your browser? Tap Share and choose Receptbok, or copy the link and paste it into the app. It picks out the name, photo, servings, time, ingredients and steps, and keeps a link to the original page. You review everything before it is saved.

This works without AI on most recipe sites, because they include the recipe in a standard format (schema.org) that the app reads directly. Some sites block apps from fetching their pages. In that case, copy the recipe text and paste it instead.

## Share recipes

Tap Share at the bottom of a recipe to send it by text message, email or any other app that takes text. It goes out as plain text with the servings and units you have on screen, so if you have scaled a cake to 12 servings in grams, that is what the other person gets. Your comment on the recipe is included.

They don't need Receptbok to read it. If they do have it, they can share the text to their own app and save it as a recipe. The photo and tags are not included.

## Text and photos

You can also import recipes from notes, such as Keep, or type them in yourself. The app reads clearly laid out text on its own. Messy text and photos need an AI, which you choose under Settings:

- Log in to OpenRouter to use free models. They have a daily limit and may use what you send for training.
- Use your own key for Gemini, Claude, OpenAI, OpenRouter or another service that follows OpenAI's format. Paid models read recipes much better than free ones.

You can photograph up to four pages of a recipe, printed or handwritten. Always check the amounts against the original, especially with handwriting.

## Cooking

Choose the number of servings and whether to see original, metric or US units. Ingredients and steps can be ticked off, and the ticks clear after 12 hours. Tap Keep screen on and the screen stays lit until you leave the recipe.

With the phone on its side, the ingredients stay on the left while you scroll through the steps on the right. The turn icon at the top of the recipe does this even if your phone's own rotation is off.

<img src="screenshots/sideways.png" width="600" alt="The recipe with the phone on its side, ingredients on the left and method on the right">

Baking recipes can be shown in grams, using weights from the Swedish Food Agency and USDA. If an ingredient is missing, you can add its weight yourself.

<img src="screenshots/grams.png" width="250" alt="The same recipe with the ingredients in grams">

Tips and background go in a comment below the steps.

## Planning and shopping

You can search by name, tag or ingredient, and pin the recipes you are about to cook so they stay at the top of the list.

The meal plan covers a week at a time and takes both recipes and your own text, such as "leftovers".

For the shopping list, choose one or more recipes, or take the whole week from the meal plan. The app adds up the ingredients, so cream in two recipes becomes one item. Tick what you already have at home and the rest goes on the list. You can add your own items, drag them into the order you want, and copy or share the list to another app.

Don't need a meal plan or a shopping list? The app asks the first time you open each tab, and you can change your mind under Settings.

## Language

Recipes are never translated, whichever language the app is in.

## Syncing between phones

Sync uses a folder in your own Google Drive. It covers recipes, photos, the meal plan, the shopping list, pins and your own weights. The app can only see files it has created there itself. With Drive connected, it also saves backups of your recipes, at most once a week.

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

Receptbok är en gratis receptbok för Android 8 och senare, på svenska och engelska. Dela en sida från en receptsajt till appen, så plockar den ut namn, bild, ingredienser och steg. Du kan räkna om portionerna, växla mellan metriska och amerikanska mått och visa bakrecept i gram. Recepten delar du vidare som vanlig text, som den som har Receptbok kan spara direkt i sin app. Medan du lagar kan skärmen hållas tänd, och med telefonen liggande står ingredienserna kvar bredvid stegen. Det finns också en matsedel för veckan och en inköpslista som räknar ihop varorna från recepten. Vill du inte ha dem tar du bort flikarna. Recepten ligger i telefonen och översätts aldrig.

[Ladda ner receptbok.apk](https://github.com/Menturan/receptbok-app/releases/latest/download/receptbok.apk) i telefonen och öppna filen. Android frågar om webbläsaren får installera appar.

De flesta receptsajter går bra utan AI. Röriga texter och foton kräver en: logga in hos OpenRouter för gratis modeller, som kan få använda det du skickar för träning, eller lägg in en egen nyckel.

Synken genom Google Drive är under test och fungerar bara för konton som jag har lagt till. Källkoden är inte publicerad.
