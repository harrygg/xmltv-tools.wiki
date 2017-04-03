## xmltv_program_copy

A program for copying and modifying elements from an XMLTV file. 
The program can:

* Replace channel names
* Remove certain sub-elements of the &lt;channel&gt; and the &lt;programme&gt;
* Add new sub-elements i.e. &lt;icon&gt;
* Remove channels that have no associated programmes

### Installation
To use the tool you need to pass the following arguments:

``` xmltv_program_copy.exe <input-xml-file> <output-xml-file> <template-xml-file>```

Example command line execution:

`xmltv_program_copy.exe epg.xml epg2.xml channels.xml`

Example template file channels.xml:
```
<?xml version="1.0" encoding="utf-8"?>
<root>
  <!-- Anything put in the elements tag has global effect -->
  <globalRules>
      <!-- any xmltv element name added inside the remove tag will be removed. 'all' means remove all sub-elements. If added it will remove all sub-elements from <channel> and <programme> tags. It will leave only 'display-name' and 'title'  --> 
      <remove>all</remove>
      <!-- any xmltv element name added to the <keep> element will be preserved --> 
      <keep>sub-title,icon</keep>
      <!-- any xmltv element added to the <add> element will be added to <channel> or <programme> elements--> 
      <add>
        <url>http://xmltvtools/</url>
      </add>
  </globalRules>
  <!-- Anything added insided a channel tag has local effect -->  
  <channels>
    <!-- 
    will copy the program for channel with name "TEST 1", while renaming it to "Channel 1" 
    will keep the 'desc' element for this channel's programme
    will add 'icon' element for this channel
    -->  
    <channel name="TEST 1" display-name="Channel 1">
      <keep>desc</keep>
      <add>
        <icon src="http://logos.com/test1.png" />
      </add>
    </channel>
    <!-- 
      will copy the program for channel with name "TEST 2" 
      will keep the 'desc', 'sub-title', 'credits' and 'country' elements for this channel's programme
      will add 'icon' element for this channel
    -->      
    <channel name="TEST 2">
      <keep>desc,sub-title,credits,country</keep>
      <add>
        <icon src="http://logos.com/test2.png" />
      </add>
    </channel>
    <!-- 
      will copy the program for channel with name "TEST 3" 
      all xmltv elements for channel's programme will be deleted leaving only the show 'title'
    -->      
    <channel name="TEST 3"></channel>
  </channels>
</root>

```