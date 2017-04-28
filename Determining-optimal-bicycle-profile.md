**In a progress, not finished yet.**

### Top

Profile Grouping|Link
---|---
General purpose bicycle profiles|[Allpurpose](#allpurpose) 
Listing-Of-Profiles-For-Supposed-Activity|[Activities](#activities)
Special purpose bicycle profiles|[Special](#special)
Cooking of own profile by guided template modifications| [Cooked](#cooked)

***

### Allpurpose

Bike Class|Comment|Link
----|----|----
Road bikes|BRouter profile for road bike| [Fastbike][BRFB]
 .  | The variant of above, penalizing high traffic|[Fastbike low traffic][BRFBLT] 
Trekking bikes|Brouter Trekking profile|[trekking.brf][BRTR] 
 .  | The same, ignoring cycleroute status|[Trekking-ignore-cr.brf][BRTRICR]
 .  | All standard Brouter|[profile list][BRALLPR]
 .  | My standard Trekking profile with neutral bias|[Trekking-Dry.brf][TRDRY] 
MTB|Zossebart's profiles|[Github repository][ZPR]
 .  | MTB profile Normal|[normal][ZMTB]
 .  | MTB profile Hard  |[hard][ZMTBH]
Special bikes| Recumbent bike (German comments) | [Recumbent][LGRD]
 .  | Velomobile - focused on speed roads (German comments)| [Velomobil][VLMB]
 .  | Tandem bike - addresses obstacles|to be provided

Go to [Allpurpose](#allpurpose) - [Activities](#activities) - [Special](#special) - [Cooked](#cooked)

***

### Activities

Purpose|Profile|Comments
---|---|---
Fast road bike|[FastBike][BRFB]|Standard Brouter profile
Fast trekking/travelling|[Trekking-Fast][TRFST] 
Non biased Trekking|[Trekking-Dry][TRDRY] or [Trekking][BRTR] /1| /1 Standard Brouter profile 
Trekking with more unpaved roads|[Trekking-MTB-Medium][TRMTB]
Trekking with stronger preference of small paved roads.|[Trekking-Smallroads][TRSMR]
Trekking with lot of unpaved roads/light MTB profile|[MTB-light][MTBL]
MTB rides|[My MTB][MTB] or zossebart's [MTB][ZMTB] or  [MTB Hard][ZMTBH]

Go to [Allpurpose](#allpurpose) - [Activities](#activities) - [Special](#special) - [Cooked](#cooked)

***

### Special

These profiles are usually made on demand of a particular user, but may find wider usage. They may need deeper modification, so they may be one-time product, not being rebased on the later templates.

Special purpose | Profile | Comment
----|----|----
Valley mode|[Trekking-valley][TRVAL]|Extra preference of flat roads of valleys, even if to be paid by steep valley escapes.
No Flats|[Trekking-No-Flat][TRNOF]|Ways that Brouter considers as flat get extra penalty, effectively more preferring up/down ways.
Mainly tracks|[Trekking-tracks][TRTRK]|Travel mainly on unpaved tracks, using MTB_factor 1.5, Smallpaved_factor -0.75, ignores bike friendly hints for main roads.
Across the Paths|[Trekking-hilly-paths][TRHIP]|For up/down MTB riders, who do not like anything but paths. Expect crazy profile behaviour in urban areas.

Go to [Allpurpose](#allpurpose) - [Activities](#activities) - [Special](#special) - [Cooked](#cooked)

***

### Cooked
General instructions|Details
----|----
Download my Trekking-Poutnik profile template|[Release version][TPL] - recommended or [Development/Beta version][TPLD]
Open it for editing in plain text editor|Like windows/Notepad or Notepad++, Linux/gedit, or Android/editor of your choice.
Perform the described text editing for desired effect below|If the action is like "**assign hills 2**", then
.|Find occurence of "**assign hills**" ( beware of possible variable white spaces ).
.|Replace then the value at "assign hills **value**" with the new value "2"


Purpose of the tweak|Action to be taken
--------------------|------------------
At wet conditions, penalize vulnerable surfaces|assign iswet 1  
Prefer more flat routes|assign hills 2
   
Go to [Allpurpose](#allpurpose) - [Activities](#activities) - [Special](#special) - [Cooked](#cooked)

***

[BRALLPR]: http://brouter.de/brouter/profiles2/
[BRFB]: http://brouter.de/brouter/profiles2/fastbike.brf
[BRFBLT]: http://brouter.de/brouter/profiles2/fastbike-lowtraffic.brf
[BRTR]: http://brouter.de/brouter/profiles2/trekking.brf
[BRTRICR]: http://brouter.de/brouter/profiles2/trekking-ignore-cr.brf
[LGRD]: http://brouter.de/brouter/profiles2/vm-forum-liegerad-schnell.brf
[VLMB]: http://brouter.de/brouter/profiles2/vm-forum-velomobil-schnell.brf

[ZPR]: https://github.com/zossebart/brouter-mtb
[ZMTB]: https://github.com/zossebart/brouter-mtb/raw/master/mtb-zossebart.brf
[ZMTBH]: https://github.com/zossebart/brouter-mtb/raw/master/mtb-zossebart-hard.brf

[TPL]: https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf
[TPLD]: https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/develop/Trekking-Poutnik.brf

[TRDRY]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/Trekking-dry.brf
[TRFST]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/Trekking-Fast.brf
[TRMTB]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/Trekking-MTB-medium.brf
[MTBL]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/MTB-light.brf
[MTB]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/MTB.brf
[TRSMR]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/Trekking-SmallRoads.brf

[TRVAL]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/Trekking-valley.brf
[TRNOF]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/Trekking-No-Flat.brf
[TRTRK]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/Trekking-tracks.brf
[TRHIP]: https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MainProfiles/Trekking-hilly-paths.brf


