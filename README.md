# Debug Message Patch (Java Edition)
In Java Edition, there is code for Log4j2 messages of the "debug" type that are not printed by default. This XML patch re-enables them, allowing you to get a look at one of the tools Mojang uses for debugging the game!

**Warning:** Do not use this patch in a production environment. The messages cause a lot of spam and will quickly flood the console/log files.

## Installation

To use this patch, download the XML file. Once that is done, you must set a JVM argument to override the default Log4j2 configuration.

For example, if you are playing Java Edition on a Linux system, you would need to set a JVM argument similar to this one:

-Dlog4j2.configurationFile=/home/john/Downloads/log4j2.xml

## Disclaimer

This patch has been released with fair use in mind; I am not affiliated with Mojang or Microsoft and do not own any of the games I have created content for. **While I work to ensure that my projects are of the best quality, they are provided with absolutely no warranty.**
