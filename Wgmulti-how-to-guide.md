
## wgmulti

wgmulti.exe is a simple accelarator for WebGrab+Plus.exe that can start multiple instances of the WebGrab process and later concatenates the xml output. 

Benefits:

* Faster overal grabbing process. 
Done by splitting the WebGrab master configuration WebGrab++.config.xml file into multiple configuration files. By default (see below for details) a single configuration file is created for every site ini in the master WebGrab++.config.xml file. 
Multiple WebGrab+Plus instances are then started in parallel for each configuration file. 
After the grabbing finsihes, the resulting xml files are merged into a single file.

For instance, if you grab programmes for 30 channels - 10 from site1.com, 10 from site2.com and 10 from site3.com, you will end up with 3 WebGrab++.config.xml with 10 channels each. wgmulti will then start 3 instances of WebGrab+Plus that will work in parallel. Ideally the grabbing process will be 3 times faster although it depends on many other things.
Once the grabboing is done, the program will automatically concat all epg.xml into one single epg.xml file just like the grabbing was done with a single WebGrab+Plus process.

* Automatically modifies programmes' timings to local time.
If your local time is +01:00 and you are grabbing a +00:00 channel then timings will be converted from:

``` <programme start="20170101083000 +0000" stop="20170101093000 +0000" channel="Channel 1"> ```  
to:  
``` <programme start="20170101093000 +0100" stop="20170101103000 +0100" channel="Channel 1"> ```



### Installation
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