####Individual Limits
Video limits can applied on each source (channel/playlist) using the `< limit=xx>` attribute. CNET for example uploads a really big amount of videos, so we will limit this channel for only 10 videos. We will also limit MMOs.com just to show how to add multiple setting attributes for one source.
```xml
<collection> Technology
	<channels>
		LinusTechTips
		Techquickie
		CNETTV < limit=10>
		techcrunch
		wired
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id limit=8>			<!--MMOs.com-->
		
	<playlists>
		PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje				<!--IGN News-->
```

If we wanted to limit all the other sources to as well, instead of going one by one we can set a global source limit using the `sLimit` attribute:
```xml
<collection> Technology
	<channels>
		LinusTechTips
		Techquickie
		CNETTV < limit=10>
		techcrunch
		wired
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id limit=8>			<!--MMOs.com-->
		
	<playlists>
		PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje				<!--IGN News-->
		
	<views>
		<feed sLimit=15>
```

Now all the sources in our collection are limited to 15 videos. CNET and MMOs.com will keep their individual settings of 10 and 8 as it overrides the global setting. If neither a global nor an individual limit is set, the source's limit will be set to a default of 20.


####Feed Limit
It is also possible to set a limit for the entire feed:
```xml
<collection climit=70> Technology
	<channels>
		LinusTechTips
		Techquickie
		CNETTV < limit=10>
		techcrunch
		wired
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id limit=8>			<!--MMOs.com-->
		
	<playlists>
		PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje				<!--IGN News-->

<collection> Technology
	<channels>
		LinusTechTips
		Techquickie
		CNETTV < limit=10>
		techcrunch
		wired
		TheAndroidizen
		UCyo2qIKo9q0ukew4WHlw2mQ < id limit=8>			<!--MMOs.com-->
		
	<playlists>
		PLraFbwCoisJBTyMjQXyP8zf3EB3sUdUje				<!--IGN News-->
		
	<views>
		<feed limit=70>
```
The default setting of 50 will be used unless you specify something else.