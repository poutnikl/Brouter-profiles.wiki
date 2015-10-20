##### Bicycle Trekking profiles
* All of them are based on the single [Trekking-Poutnik template.](https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf). It implements usage of OSM tags [Smoothness](http://wiki.openstreetmap.org/wiki/Key:smoothness#Values) and  [MTB scale](http://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) rating for combined **Roughness** track penalties. It also involves uphill/downhillcostfactors, addressing climbing/down-riding specifics and some other enhancements.

* [**Trekking-Dry**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Dry.brf) is my default trekking profile, being identical to default configuration of the template.

* [**Trekking Wet**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-wet.brf) is penalizing muddy / slicky surfaces and promoting paved roads and mainroads. 
In contrary to Trekking-Fast profile below, weather related preference shifts are not (easily) tunable for end users. OTOH, the profile distinguishes weather effect on different surface qualities.

* Note that any of Trekking MTB profile can have its wet variant by setting the global flag iswet=1. Both MTB_factor and iswet flag can be combined.

* **Trekking MTBs** for making bicycle trekking more MTB-like. Not really yet MTB profiles.

  * [**Trekking MTB light**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-light.brf) ( MTB_factor 0.2, penalties -0.2..0.2 )
  * [**Trekking MTB medium**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-medium.brf)( MTB_factor 0.5, penalties -0.5..0.5 ) 
  * [**Trekking MTB strong**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-strong.brf)( MTB_factor 1.0, penalties -1.0..1.0 ) 

  * [**Trekking MTB Profiles legend**](https://github.com/poutnikl/Brouter-profiles/wiki/Trekking-MTB-Profiles---legend)

* [**Trekking-Fast**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Fast.brf) could be also called "Trekking antiMTB profile", using negative value of _MTB_factor_ -0.5. This leads to a kind of fast bicycle profile, promoting paved roads, especially main roads, penalizing unpaved roads. It still remains rather Trekking profile. Standard Fastbike profile is more oriented to speed road bikes, being close to dedicated pedelec and velomobile profiles within [Brouter-web profile list]( http://brouter.de/brouter/profiles2/ )

* [**Trekking-Poutnik profile template development**](https://github.com/poutnikl/Trekking-Poutnik). The above profiles are derived from older "release"version of this template.