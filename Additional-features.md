# Signal Cam preview quality

In **Settings → Signal Cam**, choose between **Fast** and **Enhanced** preview quality. Fast uses one camera field for a lower processing cost. Enhanced combines both fields and uses motion-aware interpolation to reduce combing, giving a more detailed preview at the cost of additional processing. The choice is saved and applies to Signal Cam; compare both modes on the vehicle to see which works best.

# Dev Mode

Open Settings and tap the version label five times to reveal the Dev tab. It includes:

- **Performance display:** shows system and app CPU/RAM usage, load and temperature in the top-left corner until disabled.
- **Factory camera recordings:** lists existing captures from the SAIC 360 camera app and exports them to the `avm/` directory under the selected dashcam storage location. The factory app's hidden recorder can produce raw camera images and H.264 video; this tool does not start that recorder.
- **Polling rates and OEM 360 speed limit:** tune signal and foreground polling and the speed above which OEM camera launch requests are ignored. A limit of `0` means standstill only.
- **Overlay safe area, dashcam retention, storage override and reset defaults:** adjust advanced layout and recording behavior or restore the defaults.

Aggressive settings can increase system load or storage use. If behavior becomes unstable, restore the defaults and test again.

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