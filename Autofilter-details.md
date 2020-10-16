Check out https://github.com/Blackcatmaxy/Botcatmaxy/wiki/Autofilter-commands for commands setting the settings

Everything is simple and straight-forward for most types of filtering, but the bot does some complicated stuff for bad words in particular. When in doubt check out the [source code](https://github.com/Blackcatmaxy/Botcatmaxy/blob/master/BotCatMaxy/AutoFilter.cs) for the most up to date info.

First the bot goes through the message, makes all letters lowercase, and replaces certain characters with letters (this is only for bad word filtering and not website, in the future this will vary on the "security level" of each bad word checked)
* "1" and "!" replaced with "i"
* "0" replaced with "o"
* "8" replaced with "b"
* "3" replaced with "e"
* "5" and "$" replaced with "s"
* "@" and "4" replaced with "a"
* All punctuation and other symbols are stripped

For bad words that can be contained in other words, spaces are ignored  
For bad words that can't be contained in other words, each series of letters separated by a space is separated and each one is compared to the bad word 