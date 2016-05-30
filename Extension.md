When Lunar startup first time, an extension.lua file under the app directory would generate if there is not one.

This is the most important config script file of Lunar. The configure defines here controls what file can be opened / saved by Lunar, which plugins / api should be loaded for current file, and other detailed things related to current file.

Use the {LUNAR_PROJECT}/publish/extension.lua to replace the auto-generated one is recommended, because it is always updating with the latest version of Lunar and work with latest plugins, which provide more functionalities.

## function parseFileType(filename) ##



## function fileFilter() ##


## function isLegalFile(filename) ##

