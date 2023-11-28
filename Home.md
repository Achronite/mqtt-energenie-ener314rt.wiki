# mqtt-energenie-ener314rt FAQ

## Diagnosing Issues
The level of DEBUG information kept within the mqtt module as it ships is kept to a minimum.  In cases where there are issues or problems with the code the level of information output can be increased, using the ```log_level``` in the configuration file.  The log level is read and set once during startup. The valid levels, using [npmlog](https://www.npmjs.com/package/npmlog), in increasing level are:
* error   - Only logs fatal errors
* warn    + reports minor errors that do not affect normal operation
* http    + logs all incoming/outgoing messages (default)
* info    + adds startup/discovery/internal details
* verbose + all logging - use for debugging purposes

In normal operation you will not see any messages (after the 2 uncofigurable starting messages) in the log for settings 'warn' level or below.

## Advanced Debugging
If you still are having issues after setting the log_level above advanced logging can be enabled but this does require a recompilation of the dependent module [Achronite/energenie-ener314rt](https://github.com/Achronite/energenie-ener314rt).
The logging operates on 2 further levels, configured in the file (file: [energenie-ener314rt/C/energenie/trace.h](https://github.com/Achronite/energenie-ener314rt/blob/master/C/energenie/trace.h)):
* TRACE_POSIX 
* FULLTRACE

For the mqtt implementation, the `trace.h` file will be in a directory from your installation directory, this is usually at the location `node-modules/energenie-ener314rt/C/energenie/trace.h`.

In the `trace.h` file you will see these lines:
```
// uncomment next line to enable trace debug
//#define TRACE_POSIX
//#define FULLTRACE
```
1. Install node-gyp  `sudo install -g node-gyp`.
2. Edit the `trace.h` file and remove the '//' from the TRACE_POSIX line.
3. cd to base directory of the dependent node_module:
e.g. `cd ~/mqtt-energenie-ener314rt/node_modules/energenie-ener314rt`.
4. Recompile `energenie-ener314rt` by: `node-gyp configure build`.
5. Restart the mqtt application (either the service or locally dependent upon your installation)

There is also a mode FULLTRACE which gives a ton more info, you can remove the comments from that line as well if just removing TRACE_POSIX isn't enough.

If you find any code issues, report them in the Issues section.
