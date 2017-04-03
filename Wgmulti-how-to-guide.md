
1. Download the files wgmulti.exe and wgmulti.exe.config and place them into your WebGrab+Plus folder (It's the one where the WebGrab+Plus.exe exists).
2. Run by starting the wgmulti.exe.  
If started without arguments, the tool will load the configuration from WebGrab's default directory. On Windows systems it is %APPDATA%\ServerCare\WebGrab\, on Linux it's the current working folder.  
The configuration folder can be passed as an argument:  
``` wgmulti.exe <path-to-configuration-folder> ```

### Configuration

The wgmulti.exe.config file contains some configurable parameters:
* maxAsyncProcesses - the number of maximum instances of WebGrab+ the program can start
* configDir - default configuration directory
* showWebGrabConsole - Having this option to "True" will open a command line output window for each instance of WebGrab. 
* convertTimesToLocal - If set to "False" will leave the programmes timinings unmodified. Otherwise will convert them to the local time of the machine where wgmulti is executed.
* GroupChannelsBySiteIni - criteria for grouping channels. Defaults to true, meaning that it splits the master WebGrab++.config.xml into multiple files for each siteini. If false, WebGrab++.config.xml will be created fo a number of channels - depending on the MaxChannelsInGroup setting.
MaxChannelsInGroup - works only if GroupChannelsBySiteIni is set to false. The number of channels that should be added to each newly created WebGrab++.config.xml.