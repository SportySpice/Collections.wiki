Collections are defined using a custom XML file. A lot of effort and time was put into making sure these files will be highly easy to create/read/modify, your 5 year old sister could probably do it. Start by simply creating a file called xxx.xml inside userdata/addon_data/plugin.video.collections/collections and edit it with your favorite text editor. I recommend using Notepad++ or Sublime for proper text highlighting, but anything will work.

A basic collection file looks like this:
Technology.xml



[size=large][u][b]Creating Collections[/b][/u][/size]
Collections are defined using a custom XML file. A lot of effort and time was put into making sure these files will be highly easy to create/read/modify, your 5 year old sister could probably do it. Start by simply creating a file called xxx.xml inside [i]userdata/addon_data/plugin.video.collections/collections[/i] and edit it with your favorite text editor. I recommend using [url=https://notepad-plus-plus.org/]Notepad++[/url] or [url=http://www.sublimetext.com/]Sublime[/url] for proper text highlighting, but anything will work.

A basic collection file looks like this:
[b][i]Technology.xml[/i][/b]
[php]<collection> Technology
	<channels>
		LinusTechTips	
		Techquickie	
		CNETTV 	
		techcrunch	
		wired	
		TheAndroidizen[/php]

It is pretty self explanatory. On the top after the [i]<collection>[/i] tag you enter the channel's title (it does not have to be same as the file name). Below the [i]<channels>[/i] tag simply add any channel you want by its username. for Wired ( http://www.youtube.com/user/wired) the username is [i]wired[/i]. As you see, it's very easy to grab a channel's username from its own link.

Some rare channels don't have a username, instead they only have a Channel ID. For example for MMOs.com (https://www.youtube.com/channel/UCyo2qIKo9q0ukew4WHlw2mQ) the Channel ID is, you guessed it, [i]UCyo2qIKo9q0ukew4WHlw2mQ[/i]. We can add these kind of channels using the [i]id[/i] attribute:
[php]<collection> Technology
	<channels>
		LinusTechTips	
		Techquickie	
		CNETTV 	
		techcrunch	
		wired	
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id>					<!--MMOs.com-->[/php]

Notice I also added an XML comment at the end of the line: <[i]!--MMOs.com-->[/i]. This is completely optional and is ignored by the add-on. For your own organization however, it is very recommended to add these kind comments. You can add them at any line.


We can also add playlists to our collection using their ID. For IGN News (https://www.youtube.com/playlist?list=PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje) the ID is, you once again guessed it, [i]PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje[/i]. A collection using this playlist would look like this:

[php]<collection> Technology
	<channels>
		LinusTechTips	
		Techquickie	
		CNETTV 	
		techcrunch	
		wired	
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id>					<!--MMOs.com-->
		
	<playlists>
		PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje				<!--IGN News-->[/php]


And that's about it for basic collection creation. You can now go ahead and create your own collections.




[u][size=large][b]Limits[/b][/size][/u]

[b][u]Individual Limit[/u][/b]
Video limits can applied on each channel/playlist. CNET for example uploads a really big amount of videos, so we will limit this channel for only 10 videos. We will also limit MMOs.com just to show how to add multiple setting attributes.
[php]<collection> Technology
	<channels>
		LinusTechTips
		Techquickie
		CNETTV < limit=10>
		techcrunch
		wired
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id limit=8>			<!--MMOs.com-->
		
	<playlists>
		PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje				<!--IGN News-->[/php]

If we wanted to limit all the other sources to as well, instead of going one by one we can set a global limit on the first line:
[php]<collection limit=15> Technology
	<channels>
		LinusTechTips
		Techquickie
		CNETTV < limit=10>
		techcrunch
		wired
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id limit=8>			<!--MMOs.com-->
		
	<playlists>
		PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje				<!--IGN News-->[/php]

Now all the sources in our collection are limited to 15 videos. CNET and MMOs.com will keep their individual settings of 10 and 8 as it overrides the global setting. If neither a global nor an individual limit is set, the source's limit will be set to a default of 20.


It is pretty self explanatory. On the top after the <collection> tag you enter the channel's title (it does not have to be same as the file name). Below the <channels> tag simply add any channel you want by its username. for Wired ( http://www.youtube.com/user/wired) the username is wired. As you see, it's very easy to grab a channel's username from its own link.

Some rare channels don't have a username, instead they only have a Channel ID. For example for MMOs.com (https://www.youtube.com/channel/UCyo2qIK...ew4WHlw2mQ) the Channel ID is, you guessed it, UCyo2qIKo9q0ukew4WHlw2mQ. We can add these kind of channels using the id attribute:
PHP Code:
<collection> Technology
    <channels>
        LinusTechTips    
        Techquickie    
        CNETTV     
        techcrunch    
        wired    
        TheAndroidizen
        UCyo2qIKo9q0ukew4WHlw2mQ < id>                    <!--MMOs.com--> 

Notice I also added an XML comment at the end of the line: <!--MMOs.com-->. This is completely optional and is ignored by the add-on. For your own organization however, it is very recommended to add these kind comments. You can add them at any line.


We can also add playlists to our collection using their ID. For IGN News (https://www.youtube.com/playlist?list=PL...3EB3sUdUje) the ID is, you once again guessed it, PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje. A collection using this playlist would look like this:

PHP Code:
<collection> Technology
    <channels>
        LinusTechTips    
        Techquickie    
        CNETTV     
        techcrunch    
        wired    
        TheAndroidizen
        UCyo2qIKo9q0ukew4WHlw2mQ < id>                    <!--MMOs.com-->
        
    <playlists>
        PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje                <!--IGN News--> 


And that's about it for basic collection creation. You can now go ahead and create your own collections.