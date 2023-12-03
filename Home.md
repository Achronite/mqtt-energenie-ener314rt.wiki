# mqtt-energenie-ener314rt FAQ

## Diagnosing Issues
The level of DEBUG information kept within the mqtt module as it ships is kept to a minimum.  In cases where there are issues or problems with the code the level of information output can be increased, using the ```log_level``` in the configuration file.  The log level is read and set once during startup. The valid levels, using [npmlog](https://www.npmjs.com/package/npmlog), in increasing level are:
* error   - Only logs fatal errors
* warn    + reports minor errors that do not affect normal operation
* http    + logs all incoming/outgoing messages (default)
* info    + adds startup/discovery/internal details
* verbose + all logging - use for debugging purposes

In normal operation you will not see any messages (after the 2 uncofigurable starting messages) in the log for settings 'warn' level or below.

## Advanced Debugging & Troubleshooting
If you still are having issues, particularly with the communications to the board and your devices please follow the additional steps described on the FAQ for the dependent node module [energenie-ener314rt FAQ](https://github.com/Achronite/energenie-ener314rt/wiki/FAQ).

If you find any code issues, report them in the Issues section.
