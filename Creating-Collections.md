#### Basic Collections
Collections are defined using a custom XML file. A lot of effort and time was put into making sure these files will be highly easy to create/read/modify, your 5 year old sister could probably do it. Start by simply creating a file called xxx.xml inside _userdata/addon_data/plugin.video.collections/collections_ and edit it with your favorite text editor. [Notepad++](https://notepad-plus-plus.org/) or [Sublime](http://www.sublimetext.com/) are recommended for proper syntax highlighting, but anything will work. A basic collection file looks like this:



_Technology.xml_
```xml
<collection> Technology
	<channels>
		LinusTechTips
		Techquickie
		CNETTV
		techcrunch
		wired
		TheAndroidizen
```

It is pretty self explanatory. On the top after the `<collection>` tag you enter the collections's title (it does not have to be same as the file name). Below the `<channels>` tag simply add any channel you want by its username. For Wired ( http://www.youtube.com/user/wired), the username is "wired". As you see, it's very easy to grab a channel's username from its own link.






#### Channel ID
Some rare channels don't have a username, instead they only have a Channel ID. For example for MMOs.com (https://www.youtube.com/channel/UCyo2qIKo9q0ukew4WHlw2mQ) the Channel ID is, you guessed it, _UCyo2qIKo9q0ukew4WHlw2mQ_. We can add these kind of channels using the `id` attribute:

```xml
<collection> Technology
	<channels>
		LinusTechTips
		Techquickie
		CNETTV 
		techcrunch
		wired
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id>					<!--MMOs.com-->
```

Notice I also added an XML comment at the end of the line: ```<!--MMOs.com-->```. This is completely optional and is ignored by the add-on. For your own organization however, it is very recommended to add these kind comments. You can add them at any line.







#### Playlists
We can also add playlists to our collection using their ID. For IGN News (https://www.youtube.com/playlist?list=PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje), the ID is, you once again guessed it, _PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje_. A collection using this playlist would look like this:
```xml
<collection> Technology
	<channels>
		LinusTechTips	
		Techquickie	
		CNETTV 	
		techcrunch	
		wired	
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id>					<!--MMOs.com-->
		
	<playlists>
		PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje				<!--IGN News-->
```


####Summary
That's about it for basic collection creation. As you see, it's very simple. You can now go ahead and create your own collections!