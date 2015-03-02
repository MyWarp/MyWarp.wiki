MyWarp allows you to configure every message users will ever see when using the plugin. Using this system allows you to adjust the plugin perfectly to the needs of your server, whether you want to translate everything for non-english speakers or just adjust some messages so they fit the theme of your server (RPG...), everything is possible. Not changeable are error messages that are only visible in the console due to security concerns.

>**Attention:** User configurable translations are not yet available in MyWarp3. The information below apply for MyWarp 2.6.x.

After a complete rewrite with version 2.6.4, the feature uses yaml-formatted resource bundles, the Java standard for localizations. In addition, dynamic per-player localizations where added for multi-language servers.

MyWarp comes with two pre-configured language-files, English and German. You will notice the files in the plugin directory.

## Configuration
Translations can be configured in the appropriate section in the configuration file. While you can turn of the dynamic translation per player, localizations are always used.

```YAML
localization:
  defaultLocale: en_US
  perPlayer: true
```

* `defaultLocale` The locale that is used as a default, e.g. for the console or in Dynmap.
* `perPlayer` Whether each player will receive the matching translation for their locale set in the client (see below). If disabled, everybody will see the locale set under `defaultLocale`.

**Note:** The syntax for the locale here and elsewhere follows the Java standard as described [here](http://www.oracle.com/technetwork/java/javase/javase7locales-334809.html) (first part represents the language, last part the country).

## Using localization files
The huge benefit from Java resource bundles over custom implementations is the parent-child structure that they implement. It allows to easily modify existing translations for country specific exceptions (think of differences between British and American english) without needing to rewrite the whole localization-file. Also they provide automatic fallbacks for not supported languages.

**Note:** Localization files follow a strict naming convention. Each file starts with `mywarp_lang` and is then follows by the locale it belongs (e.g. `mywarp_lang_en.yml` for plain english, `mywarp_lang_en_US.yml` for American english).

### Understand the Parent-Child Structure
The structure comes into affect when a child bundle does not exist or does not contain the value needed. Than the value is taken from the parent bundle. If also does not exist here, it is taken from the parent of the former parent and so one. Only if none of the parents contains the value an exception is thrown.

To understand the three (or, in rare contexts, even four) level structure, it might be worth to look at an example. Given that there a three localization files:
1. `mywarp_lang.yml`
2. `mywarp_lang_en.yml`
3. `mywarp_lang_en_US.yml`
The first bundle (`mywarp_lang.yml`) is the parent of the second (`my warp_lang_en.yml`), and the second is the parent of the third (`mywarp_lang_en_US.yml`).

However, if there would be fourth bundle, `mywarp_lang_en_GB.yml`, it would also be the child of the second bundle, since both, the third and the fourth, are english and only differ in the country (`US` vs. `GB`) they belong to.

### Benefit from the Parent-Child Structure
The described structure comes into effect when a user need a translation that does not exist. Looking at the example above, if a user requests a translation using `en_US` as locale, the mechanisms loads the third bundle and everything is fine.
But if a user requests a translation using `en_GB`, the mechanisms searches for the corresponding bundle, `mywarp_lang_en_GB.yml` with does not exist. Then, it looks at the parent of the non existing bundle, the second-level `mywarp_lang_en.yml` witch exists and takes the requester value from there.
Same goes for a locale that does not exist at all, e.g. `de_DE`. second and third level do not exist, so the mechanisms uses the existing parent of the second level, the default bundle `mywarp_lang.yml` which would be english too.

This logic does not only apply for missing files, but also for missing keys in a translation. If `mywarp_lang_en_US.yml` lacks a requested key, the mechanisms will fall back to the parent that provides it etc. This can be used to quickly create modifications for certain, country specific aspects. Imagine that `mywarp_lang_en.yml` is written in British english, and you want to create a appropriate localization for Americans. To do so, you would simply create `mywarp_lang_en_US.yml`, which _only_ contains the values, that actually differ from those in the parental bundle.

## Variables
Within each translation you will find several kinds of variables that need to be understood to create custom localizations.

### Dynamic variables
Most messages contain parts, that are dynamically altered when used, e.g. the warp-removal message always shows the name of the warp that was just removed. To do so, the corresponding translations contain placeholders that are replaced at runtime with the needed string. A placeholder is always enclosed in braces.

**Attention: ** Java escapes braces by enclosing them in quotes. `{0}` is a placeholder, `'{0}'` is not and will be outputted as `{0}`. If you want to output a replaced placeholder enclosed with quotes, you need to double the quotes: `''{0}''` would output as `'DYNAMIC-TEXT'`.

A full explanation of this behaviour, provided by Java's MessageFormat standard, would be beyond the scope of this article, but I try to describe the mechanisms used briefly so you can understand them when reading them in a localization file. More informations can be found in the [official documentation](http://docs.oracle.com/javase/7/docs/api/java/text/MessageFormat.html).

#### String Placeholders
A normal placeholder just stands for a string and is just written as a number, enclosed by braces. An example would be the already mentioned warp-removal message:

	You have deleted ''{0}''.

When using the message, MyWarp will replace the `{0}` with the name of the warp that was just removed.

If a message used multiple placeholders for different Strings, the number in the braces is incremented. In most, if not all, cases, the logic follows the order of usage in the english translation (the first placeholder has the lowest number etc.) A perfect example is the message sender to a player that successfully uses the give command:

	You have given ''{0}'' to {1}.

#### Number placeholders
Placeholders for numbers are a bit more difficult, as the final format depends from language to language. Therefore, Java needs to know that is works with a number to format it accordingly. This special information is given by using a special placeholder, `{0,number}` or even `{0, number, integer}` for integers only. Once again, the number just represents with value the placeholder stands for, the rest just indicates that Java needs to thread the value accordingly. A perfect example is the message a user sees when starting w warp-warmup:

	You will be teleported to ''{0}'' in {1,number} seconds.

#### Choice Formats
There are also some messages where the whole grammar of the sentence needs to chance as a result of a number (plural instead of singular). In Java, this is done by using a choice format. A choice format is another special placeholder that takes a number and outputs different words depending on predefined conditions (higher, lower than etc).

It is best described by an example, here the message, a user sees, when trying to access a page of a paginated command (like warp-listing) that does not exist:

	There {0,choice,1#is only one page|1<are only {0, number, integer} pages} in total."

Th first part, `0,choice` tells Java it deals with a choice format. All party after that, each separated by commas, are the conditions. Here, of the given number is 1, `only one page` is outputted, but if the number is greater than 1, `are only DYNAMIC-NUMBER pages` is outputted.

### Formatting Codes
You can control the formatting of each message by using the well-known Minecraft formatting codes with a `&`:

|variable|description|
|----|----|
|&0|Colours the following text in **Black**
|&1|Colours the following text in **Dark Blue**
|&2|Colours the following text in **Dark Green**
|&3|Colours the following text in **Dark Aqua**
|&4|Colours the following text in **Dark Red**
|&5|Colours the following text in **Purple**
|&6|Colours the following text in **Gold**
|&7|Colours the following text in **Gray**
|&8|Colours the following text in **Dark Gray**
|&9|Colours the following text in **Blue**
|&a|Colours the following text in **Green**
|&b|Colours the following text in **Aqua**
|&c|Colours the following text in **Red**
|&d|Colours the following text in **Light Purple**
|&e|Colours the following text in **Yellow**
|&f|Colours the following text in **White**
|&k|**Obfuscates** the following text (making it unreadable)
|&l|Formates the following text in **Bold**
|&m|**Strikethrough** the following text
|&n|**Underlines** the following text
|&o|Formates the following text in **Italic**
|&r|**Resets** all used values (white, non formated text)

For a better understanding of colour and formatting you might want to have a look at the corresponding [articel](http://www.minecraftwiki.net/wiki/Formatting_codes) in the Minecraft-Wiki.

### Welcome Messages
Welcome messages have a special set of usable variables that can be used in both, the default-message that is defined in the localization-file and in-game when changing welcome messages via `/warp welcome`. These values are assigned whenever a user sees a welcome message:

|variable|description|
|----|----|
|%creator%|The creator of the warp.
|%loc%|The location of the warp (e.g. _(20, 64, -512)_).
|%player%|The name of the player who visits the warp.
|%visits%|The current number of visits.
|%warp%|The name of the warp.
|%world%|The name of the world the warp is located in.

**Note:** Welcome messages also support the formatting codes mentioned above, both in the localization-file and in-game.

## Keep custom language-files up-to-date
Localizations bundled with MyWarp will always be updated automatically, when new keys are added with a plugin update. Custom localizations, meaning languages that MyWarp does not provide, must be updated manually. Missing keys are taken from the appropriate parental bundle, as described above.
