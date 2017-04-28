**In a progress, not finished yet.**

### Top

Profile Grouping|Link
---|---
General purpose bicycle profiles|[Allpurpose](#allpurpose) 
Tuned/biased bicycle profiles|[Tuned](#tuned)
Special purpose bicycle profiles|[Special](#special)
Cooking of own profile by guided template modifications| [Cooked](#cooked)
Listing-Of-Profiles-For-Supposed-Activity|[Activities](#activities)

***
### Allpurpose

Bike Class|Comment|Link
---|---|---
Road bikes|BRouter profile for road bike| [Fastbike][BRFB]
 -  | The variant of above, penalizing high traffic|[Fastbike low traffic][BRFBLT] 
Trekking bikes|Brouter Trekking profile|[trekking.brf][BRTR] 
 -  | The same, ignoring cycleroute status|[Trekking-ignore-cr.brf][BRTRICR]
 -  | All standard Brouter|[profile list][BRALLPR]
 -  | My standard Trekking profile with neutral bias|[Trekking-Dry.brf][TRDRY] 
MTB|Zossebart's profiles|[Github repository][ZPR]
 -  | MTB profile Normal|[normal][ZMTB]
 -  | MTB profile Hard  |[hard][ZMTBH]
Special bikes| Recumbent bike (German comments) | [Recumbent][LGRD]
 -  | Velomobile - focused on speed roads (German comments)| [Velomobil][VLMB]
 -  | Tandem bike - addresses obstacles|to be provided

Go to [Allpurpose](#allpurpose) - [Tuned](#tuned) - [Special](#special) - [Cooked](#cooked) - [Activities](#activities)
***
### Tuned

Go to [Allpurpose](#allpurpose) - [Tuned](#tuned) - [Special](#special) - [Cooked](#cooked) - [Activities](#activities)
***
### Special

Go to [Allpurpose](#allpurpose) - [Tuned](#tuned) - [Special](#special) - [Cooked](#cooked) - [Activities](#activities)
***
### Cooked

* Download my Trekking-Poutnik profile template
   * [Release version][TPL] - recommended or [Development/Beta version][TPLD] - experimental

* According to the intended modification of profile behavior, perform the written action. 
* If the action is like "assign hills 2", then
   * Open the look at the above template for the "assign hills" ( beware of possible variable white spaces ). Replace then "assign hills value" with "assign hills 2"


Purpose of the tweak|Action to be taken
--------------------|------------------
At wet conditions, penalize vulnerable surfaces|assign iswet 1  
Prefer more flat routes|assign hills 2



   
Go to [Allpurpose](#allpurpose) - [Tuned](#tuned) - [Special](#special) - [Cooked](#cooked) - [Activities](#activities)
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

Go to [Allpurpose](#Allpurpose) - [Tuned](#Tuned) - [Special](#Special) - [Cooked](#Cooked) - [Activities](#Activities)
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

