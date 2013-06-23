MyWarp allows you to configure every message users will ever see when using the plugin. Using this system allows you to adjust the plugin perfectly to the needs of your server, weather you want to translate everything for non-english speakers or just adjust some messages so they fit the theme of your server (RPG...), everything is possible. Not changeable are error messages that are only visible in the console, mostly due to security concerns.

MyWarp comes with to pre-configured language-files, English (which is the default) and German. You will notice the files in the plugin directory.

## Configure which file MyWarp uses
To use another language-file you need to change the locale in MyWarps configuration file, which points to the English one by default:

    locale:
      locale: en_US

So if you want to use the German language-file (`de_DE.txt`) you would set `locale` to `de_DE` and than reload the plugin via `/warp reload`

## Creating your own language file
The simplest way to create a new language file is to copy one of the default ones, rename it to your language and edit it. To allow all possible characters Minecraft allows, language files are encoded in **UTF-8**. When editing the file, **you must not use a different encoding** of things will get messy. If you are using Windows, you might want to use [Notepad++](http://notepad-plus-plus.org/) to edit the file.

Every entry consists of a key and a message. Lines starting with '#' are ignored, so they can be used for comments:

    #This is an example
    error.noSuchWarp.suggestion:No such warp '%warp%'. Did you mean '§f%suggestion%§c'?

The message (in the example above: _No such warp '%warp%'. Did you mean '§f%suggestion%§c'?_) is the part you want to change.

## Variables
Several messages contain variables that are replaced dynamically whenever the message is used. If you look at the example above, you will see _%warp%_ and _%suggestion%_. Both are replaced, _%warp%_ is replaced with the name of the not existing warp, _%suggestion%_ with the warp suggested by the plugin. So if a user wants to warp to the non existing warp _arm_, and MyWarp thinks he might mean _farm_, the message send to the user will look like this (ignoring color-variables): _"No such warp 'arm'. Did you mean 'farm'?"_

### Formatting Codes
Apart from these context depending variables there are two global variables you might want to use: new-line and colour-codes:

|variable|description|
|----|----|
|%n|Makes a new line
|§0|Colours the following text in **Black**
|§1|Colours the following text in **Dark Blue**
|§2|Colours the following text in **Dark Green**
|§3|Colours the following text in **Dark Aqua**
|§4|Colours the following text in **Dark Red**
|§5|Colours the following text in **Purple**
|§6|Colours the following text in **Gold**
|§7|Colours the following text in **Gray**
|§8|Colours the following text in **Dark Gray**
|§9|Colours the following text in **Blue**
|§a|Colours the following text in **Green**
|§b|Colours the following text in **Aqua**
|§c|Colours the following text in **Red**
|§d|Colours the following text in **Light Purple**
|§e|Colours the following text in **Yellow**
|§f|Colours the following text in **White**
|§k|**Obfuscates** the following text (unreadable)
|§l|Formates the following text in **Bold**
|§m|**Strikethrough** the following text
|§n|**Underlines** the following text
|§o|Formates the following text in **Italic**
|§r|**Resets** all used values (white, non formated text)

For a better understanding of colour and formatting you might want to have a look at the corresponding [articel](http://www.minecraftwiki.net/wiki/Formatting_codes) in the Minecraft-Wiki.

### Welcome Messages
Welcome messages have a special set of usable variables that can be used in both, the default-message that is defined in the language-file and in-game when changing welcome messages via `/warp welcome`. These values are assigned whenever a user sees a welcome message, so essentially this allows some sort of dynamic:

|variable|description|
|----|----|
|%creator%|The creator of the warp.
|%loc%|The location of the warp (e.g. _(20, 64, -512)_).
|%player%|The name of the player who visits the warp.
|%visits%|The current number of visits.
|%warp%|The name of the warp.
|%world%|The name of the world the warp is located in.

## Keep custom language-files up-to-date
MyWarp will automatically detect if the language-file you are using is complete (meaning, if it contains all used keys). If not - which could easily happen if new messages were added to the plugin with an update - the missing messages will be added automatically. For languages that are not supported out-of-the-box the English translation will be used.