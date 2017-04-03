## xmltv_time_modify

The tool modifies the timings for channel programmes in an xmltv guide. 

``` xmltv_time_modify <input-xml-file> [input-xml-file] [config-file] ```

Examples:
If you provide only an input EPG file, the tool will convert all programme timings to local time and save the changes in the input file.
 ``` xmltv_time_modify.exe epg.xml ``` 

If you provide an input and output EPG files, the tool will convert all programme timings to local time and save the changes in the output file. 
 ``` xmltv_time_modify.exe epg.xml epg2.xml ``` 

If you provide an input and output EPG files and settings XML file, the tool will correct all programme timings as per the settings in the chans2correct.xml. 
 ``` xmltv_time_modify.exe epg.xml epg2.xml chans2correct.xml ``` 
