# How does the multi language support work

The app uses Android's built-in resource localization system. There is no custom locale detection code in the app.

### How Android chooses the language

Android automatically reads the device's current system locale and loads the matching resource folder.

**Current setup:**

- Default/fallback strings: app/src/main/res/values/strings.xml 
- German strings: app/src/main/res/values-de/strings.xml

**Behavior:**

If the device language is German, Android uses values-de/strings.xml

If no matching translation exists, Android falls back to values/strings.xml (englisch)

Everything is resolved automatically by Android when the UI references @string/....

## How to add a new language yourself 
1. Create a new folder in `app/src/main/res/`
2. Name it using Android **locale qualifiers**, for example:

- values-fr for `French`
- values-tr for `Turkish`
- values-es for `Spanish`


3. Add a strings.xml file inside that folder
4. Copy the keys from the default values/strings.xml
5. Translate only the values, not the keys


### Best practices

- Keep values/strings.xml complete. It is the fallback language.
- Put UI text into string resources whenever it should be translated.
- Hardcoded text in layouts or Java (like Credits) will not be localized automatically.
- For intentionally fixed text, hardcoding is acceptable, but it should be a conscious choice.