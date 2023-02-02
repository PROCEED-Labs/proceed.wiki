Here we explain the error handling of the PROCEED engine. Because of the domain and the platform-independence this can become a little bit more complicated than usual.

**Types of errors and the general approach:**

- *Warning*: warning log message
- *Non-critical*: error log message, no system shutdown, reset to reasonable default
- *Critical*: error log message, system shutdown

## Configuration errors

It is possible to set wrong configuration values either before the start (config.json), at start (CLI) or at runtime. The runtime changes are persisted, so that the changed config value is also applied at the next engine start. 

If the set value is wrong, this can become tricky, because on Android you can only set the configuration as long as the engine runs. That is why:

>>> 
**Type:** Non-critical

**Log message:** Error level

**Handling:** 
- if possible catch and signal error to user 
- if possible reset to previous or default value
- no system shutdown because on Android it must be possible to restart the engine to be able to change wrong values that could not be catched previously 

**Example**: the TCP port of the HTTP endpoints. the set value can be occupied by some other process.
>>>

## Business process execution errors

tbd



