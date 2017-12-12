**NOTE! The tool is experimental and might contain bugs. Feel free to report them.**

## wgmulti

wgmulti.exe is a simple accelarator for WebGrab+Plus.exe that can start multiple instances of the WebGrab process - a single instance per siteini. At the end all channel EPG data is combined in a single epg file.

** The tool now accepts a JSON based configuration file instead of the default WebGrab++.config.xml. It's almost the same as the XML but in JSON format with one great benefit - it allows you to add multiple siteinis per channel. **

A couple of the key features:

* Faster overal grabbing process. 
Done by splitting the WebGrab master configuration WebGrab++.config.xml file into multiple configuration files. By default (see below for details) a single configuration file is created for every siteini in the master WebGrab++.config.xml file. 
Multiple WebGrab+Plus instances are then started in parallel for each configuration file. 
After the grabbing finsihes, all channels xml files are merged into a single file.

* Automatically modifies programmes' timings to local time.
If your local time is +01:00 and you are grabbing a +00:00 channel then timings will be converted from:

``` <programme start="20170101083000 +0000" stop="20170101093000 +0000" channel="Channel 1"> ```  
to:  
``` <programme start="20170101093000 +0100" stop="20170101103000 +0100" channel="Channel 1"> ```

* Automatically adds offset to programmes' timings.

For instance, let's say you grab programmes for 30 channels - 10 from site1.com, 10 from site2.com and 10 from site3.com and every channel takes 1 minute to be grabbed.
If using the regular WebGrab+Plus.exe, the grabbing will take you 30 channels * 1 minute = 30 minutes.
If using the wgmulti tool, you will end up with 3 WebGrab++.config.xml with 10 channels each. wgmulti will then start 3 instances of WebGrab+Plus that will work in parallel and grab 3 channels at a time. Ideally the grabbing process will be 3 times faster even though it might depend on many other factors. 
Once the grabboing is done, the program will automatically concat all epg.xml into one single epg.xml file just like the grabbing was done with a single WebGrab+Plus process.

* Persistant grabbing - When using a JSON configuration file (wgmulti.config.json) instead of the default WebGrab++.config.xml, you can assign multiple siteinis per channel. In case the first siteini doesn't work and there are no programmes grabbed, the grabbing will be restarted with the second siteini. The grabbing process for a channel will be repeated until a program is grabbed or until there are no more siteinis for that channel. A demo JSON config file can found at: **[wgmulti.config.json](https://raw.githubusercontent.com/harrygg/xmltv-tools/master/wgmulti.config.json)**

### Installation
1. Download the files **[wgmulti](https://github.com/harrygg/xmltv-tools/blob/master/wgmulti.exe?raw=true)** and **[wgmulti.exe.config](https://github.com/harrygg/xmltv-tools/blob/master/wgmulti.exe.config?raw=true)** ( and **[wgmulti.config.json](https://raw.githubusercontent.com/harrygg/xmltv-tools/master/wgmulti.config.json)**
 in case you want to take advantage of the benefits of a JSON config) 
3. Place the files into your WebGrab+Plus folder (It's the one where the WebGrab+Plus.exe exists) or place them anywhere on the file system and add the appropriate settings (WebGrabFolder and ConfigDir) to wgmulti.exe.config file.
2. Run by starting the wgmulti.exe. 
If started without arguments, the tool will load the configuration from WebGrab's default directory. On Windows systems it is %APPDATA%\ServerCare\WebGrab\, on Linux it's the current working folder.  
The configuration folder can be passed as an argument:  
``` wgmulti.exe <path-to-configuration-folder> ```

### Configuration

The wgmulti.exe.config file contains some configurable parameters. The most important are:
* **MaxAsyncProcesses**- the number of maximum instances of WebGrab+Plus.exe the program can start. By default it's 10, but feel free to increase it if you have good hardware and decent network bandwidth.
* **UseJsonConfig** - true or false - whether to use a JSON config file. If false, the default WebGrab++.config.xml config file will be used. A JSON config file enables you to specify multiple siteinis per channel and grabbing will be done in multiple rounds. If after the initial grabbing a channel has no programmes, the grabbing will be attempted again with the next available siteini until programmes are grabbed or until there are no more siteinis.
* **ShowWebGrabConsole** - Having this option to "True" will open a command line output window for each instance of WebGrab. Good for debugging purposes.
* **ConvertTimesToLocal** - If set to "False" will leave the programmes timinings unmodified. Otherwise will convert them to the local time of the machine where wgmulti is executed.


### JSON Configuration file

Once you run the wgmulti.exe tool with the default settings it will automatically convert the WebGrab++.config.xml to wgmulti.config.json. 
In order to grab with the JSON config file, change the property "UseJsonConfig" in the wgmulti runtime configuraiton file (wgmulti.exe.config) to true.

To add multiple siteinis per channel:
Open wgmulti.config.json and go to the desired channel
Add as many siteini elements as you want. The grabbing is done in the order of the siteini elements. If grabbing with the first siteini returns no programmes, the tool will restart the grabbing with the next available siteini in the list. 

Each siteini element has 2 mandatory attributes - "name" and "xmltv_id". Name is the name of the siteini file without the ".ini" extension. "xmltv_id" is the xmltv_id used in the siteini.

Simple example:

`{`

  `"site_id": "index_hbo",`

  `"name": "hbo.bg"`

`}`

Complex example - used for copying channel data from other EPG files (that someone already grabbed for you :) ):

`{`

  `"path": "http://path-to-already-existing-epg/epg.xml.gz",`

  `"site_id": "HBO 1 ID",`

  `"name": "READY_EPG",`

  `"type": "copy"`

`}`

In the above case, the siteini element has 2 additional attributes - "path" and "type". With this configuration, the wgumlti tool will not use WebGrab to scrub the channel EPG. Instead, it will copy the channel EPG from an already existing xmltv file. The "path" attribute should point to a valid xmltv file in XML or GZIP format. 
The "site_id" attribute should specify the channel id of the channel we want to copy.





