# Debugging with the SpelSylt Engine

## Debug Logging

Currently the SpelSylt engine allows for basic debugging in form of logging.

### Setting the log level
The engine provides you with four basic log levels. This is the basic guidelines for how to use them:
* **Verbose** - All non critical messages
* **Log** - All messages that can not be considered a problem but still provides important information
* **Warning** - All messages that will not lead to the application breaking but still may end up with undesirable results
* **Error** - All messages that will lead to the application breaking in one way or another. These breakages must not result in assertion.

You can set the log level by uncommenting the one you want in _main.cpp_.
**Only the last call to set the log level will have any effect!**
Log levels raise in importance in the order shown above. I.e a log level of verbose will log all things, Warning on the other hand will only result in logs for warnings and errors

### Logging to file

Logging to file is an optional step to avoid losing important information in the case of an assert or if the output window is accidentally closed (or for sending to someone with more knowledge about what might trigger the log).

To enable logging to file, simply make sure a call to the macro **LOG_TO_FILE** is made. Logs are then located in bin/DebugLogs/ with a filename that reads SessionLog [Date] [Time].log.
