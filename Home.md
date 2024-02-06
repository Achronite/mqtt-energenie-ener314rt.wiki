# mqtt-energenie-ener314rt FAQ

## Diagnosing Issues
The level of DEBUG information kept within the mqtt module as it ships is kept to a minimum.  In cases where there are issues or problems with the code the level of information output can be increased, using the ```log_level``` in the configuration file.  The log level is read and set once during startup. The valid levels, using [npmlog](https://www.npmjs.com/package/npmlog), in increasing level are:
* error   - Only logs fatal errors
* warn    + reports minor errors that do not affect normal operation
* http    + logs all incoming/outgoing messages (default)
* info    + adds startup/discovery/internal details
* verbose + all logging - use for debugging purposes

In normal operation you will not see any messages (after the 2 unconfigurable starting messages) in the log for settings 'warn' level or below.

## Advanced Debugging & Troubleshooting
If you still are having issues, particularly with the communications to the board and your devices please follow the additional steps described on the FAQ for the dependent node module [energenie-ener314rt FAQ](https://github.com/Achronite/energenie-ener314rt/wiki/FAQ).

If you find any code issues, report them in the Issues section.

## Using the 'develop' Branch
The `develop` branch of [mqtt-energenie-ener314rt](https://github.com/Achronite/mqtt-energenie-ener314rt/tree/develop) and the dependent repository [energenie-ener314rt](https://github.com/Achronite/energenie-ener314rt/tree/develop) contain any work in progress before it is released into `master`.  You may be asked to use this version instead if you are working with the developer on new features or bug fixes.

The instructions for installing the develop version **with a newer version of [energenie-ener314rt](https://github.com/Achronite/energenie-ener314rt/tree/develop)** differ from the standard instructions as follows:

4) Download the 'develop' branch of the application
```
wget https://github.com/Achronite/mqtt-energenie-ener314rt/archive/refs/heads/develop.zip
unzip develop.zip
```

5) `cd mqtt-energenie-ener314rt-develop`

6) If you require a newer version of the dependent module [energenie-ener314rt](https://github.com/Achronite/energenie-ener314rt/tree/develop), this can be installed as follows, otherwise skip this step:
```
mkdir node_modules
cd node_modules
wget https://github.com/Achronite/energenie-ener314rt/archive/refs/heads/develop.zip
unzip develop.zip
mv energenie-ener314rt-develop energenie-ener314rt
cd energenie-ener314rt
npm install
cd ../..
```
7) Install the other node dependencies:
```
npm install
```
> NOTE: If this fails, remove `package-lock.json` and retry

8) Copy over your `config.json` from your other installation

9) Stop the production version running (if not already done so): e.g `sudo systemctl stop mqtt-energenie-ener314rt`

10) Start the application manually using `node app.js`




