##### Bicycle Trekking profiles

* My profiles are primarily intended for bike trekking, but can be tuned toward road usage or MTB usage. 

* For road bikes, consider also usage of Fastbike/Velomobile/Pedelec/Recumbent profiles. Similarly, for serious MTB usage, consider true MTB profiles. See [Standard profiles](http://brouter.de/brouter/profiles2/), [Brouter discussion group](https://groups.google.com/forum/#!forum/osm-android-bikerouting) , where you can as well subscribe for [email interface](mailto:osm-android-bikerouting@googlegroups.com).

* The basis for profiles is the release version of [Trekking-Poutnik template.](https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf).  
It implements usage of OSM tags [Smoothness](http://wiki.openstreetmap.org/wiki/Key:smoothness#Values) and  [MTB scale](http://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) for combined **Roughness** track penalties. It also involves uphill/downhillcostfactors, addressing climbing/down-riding specifics and some other enhancements.

* [**Trekking-Dry**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Dry.brf) is my default trekking profile, being identical to default configuration of the template.

* [**Trekking Wet**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-wet.brf) is penalizing muddy / slicky surfaces and promoting paved roads and mainroads. Weather related preference shifts are fixed, but the profile distinguishes weather effect on different surfaces.

* **Trekking MTBs** are experimental, making bicycle trekking more MTB-like.  
    [More verbose comments](https://github.com/poutnikl/Brouter-profiles/wiki/Trekking-MTB-Profiles---legend)

  * MTB_factor 0.2 --->  [**Trekking MTB light** ](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-light.brf)     
  * MTB_factor 0.5 --->  [**Trekking MTB medium**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-medium.brf)
  * MTB_factor 1.0 --->  [**Trekking MTB strong**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-strong.brf)
  * MTB_factor -0.5 -->  [**Trekking-Fast**      ](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Fast.brf) ( "antiMTB" )

