MyWarp is fully localized. Every message a user will ever see can be altered and either translated into the user's language, or rewritten to fit your server's theme (think of RPGs...) more closely.

By default, MyWarp bundles multiple user contributed localizations. More localizations can be manually added or, even better, contributed at the [official localization page](https://crowdin.com/project/mywarp) provided by crowdin.

## Configuration

Localizations can be configured in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `localization.defaultLocale` | The locale to be used as default, e.g. when displaying messages in the console. |
| `localization.perPlayer` | Controls whether players will receive localized messages using their client's locale. If set to `false`, messages will have the default locale. |

> **Note:** The syntax for the locale follows the Java standard as described [here](http://www.oracle.com/technetwork/java/javase/javase7locales-334809.html): The first part represents the language, the last part the country.

## Using custom localizations
MyWarp bundles several user contributed localizations. If you want to translate MyWarp into your language, or correct a mistake in an existing translation, please contribute the change at the [official crowdin page](https://crowdin.com/project/mywarp) so others can benefit too. New translations are always greatly appreciated.

### Adding new translations
To add new translations, a set of nested folders needs to be created inside of MyWarp's plugin folder so that the following path exists: `mywarp-plugin-folder/lang/io/github/mywarp/mywarp/lang/`. New translations can be added to the inner `lang` folder.

Translations are correctly named [properties](https://en.wikipedia.org/wiki/.properties) files, **encoded with UTF-8**. The easiest way to manually start with a new translation is to copy the English files bundled by MyWarp, and translate the content. To do so, copy all files ending with `_en` from [here](https://github.com/MyWarp/MyWarp/tree/master/mywarp-core/src/main/resources/io/github/mywarp/mywarp/lang) and [here](https://github.com/MyWarp/MyWarp/tree/master/mywarp-bukkit/src/main/resources/io/github/mywarp/mywarp/lang) into the inner `lang` folder. Translate the content (using placeholders as described below), than replace the `_en` with the actual locale of your files. For example, if the `Commands_en.properties` was translated to Italian, it needs to be renamed to `Commands_it.properties`.

If your locale is country specific (e.g. you have separated translations for Italian as spoke in Italy and Italian as spoke in Swiss), you can also include the country within the locale (e.g. `_it_IT` for Italian Italian, and `_it_CH` for Swiss Italian). It is recommended to move all translations common for both countries to a parent file that simply uses the languages locale (e.g. `_it`). Child bundles will resolve missing translations via the parent bundle.

>**Note:** Translations can also be created online on the official translation page. The editor is much simpler to use than the process described above and handles naming conventions and variables automatically.

### Overwriting bundled translations
Translations bundled by MyWarp can be overwritten. To do so, create the nested folder structure as described above, and copy the file you wish to overwrite into the inner `lang` folder. Make the changes you wish, but kept the name.

After a restart or reload, the new file is used instead of the old one.

> **Note:** MyWarp bundles default translations that are used whenever no translations for a certain locale exists. These files are equivalent to the english versions but do not have a locale suffix. They cannot be overwritten.

### Understanding variables
Several messages contain placeholders that are dynamically filled with content. Placeholders are enclosed in braces.

> **Note:** Java escapes braces by enclosing them in quotes. If you want to output a replaced placeholder enclosed with quotes, you need to enclose it with four quotes, e.g. `''{0}''`.

A full explanation of this behavior, witch is provided by Java's [MessageFormat](http://docs.oracle.com/javase/7/docs/api/java/text/MessageFormat.html), would be beyond the scope of this article, but the mechanism should be explained briefly so it can be understood when working with translations.

#### String placeholders
A normal placeholder is replaced by a string. It consists of a number enclosed by braces. If a message used multiple placeholders for different strings, they have different numbers.

Example:
* `You have uninvited {0} from ''{1}''.`

#### Number placeholders
A number placeholder is replaced by a number. To correctly format the number, the placeholder includes information over the typ of number (integer, decimal etc.). For decimals, hashes control how many numbers are displayed after the comma.

Examples:
* Integer value: `Warp names can only contain {0, number, integer} characters.`
* Decimal value (rounded to three numbers after the comma): `({0,number,#.###} visits per day)`

#### Choice placeholders
A choice placeholder is used when the grammar of the sentence needs to change as the result of a number (e.g. singular instead of plural). The placeholder can be read as a definition of what text to use for what number or range of numbers.

Example:
* If the number is one, `only one page` is displayed. If it is larger than 1, the text with the number is displayed: `There {0,choice,1#is only one page|1<are only {0, number, integer} pages} in total.`

### Welcome Messages
Welcome messages have a special set of variables that can be used in the default welcome message (defined in the corresponding translation), as well as in when editing the welcome message in game:

|variable|description|
|----|----|
|`%creator%`|The creator of the warp.
|`%loc%`|The location of the warp (e.g. `(20, 64, -512)`).
|`%player%`|The name of the player who visits the warp.
|`%visits%`|The current number of visits.
|`%warp%`|The name of the warp.
|`%world%`|The name of the world the warp is located in.