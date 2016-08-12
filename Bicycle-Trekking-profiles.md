* These profiles are primarily intended for bike trekking, but can be - and some are -  tuned toward the road or MTB bikes. 

* For road bikes, consider also usage of Fastbike/Velomobile/Pedelec/Recumbent profiles. Similarly, for serious MTB usage, consider true MTB profiles. See [Standard profiles](http://brouter.de/brouter/profiles2/), [Brouter discussion group](https://groups.google.com/forum/#!forum/osm-android-bikerouting) , where you can as well subscribe for [email interface](mailto:osm-android-bikerouting@googlegroups.com).

* The basis for profiles is the [Trekking-Poutnik template.](https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf). It implements usage of OSM tags [Smoothness](http://wiki.openstreetmap.org/wiki/Key:smoothness#Values) and  [MTB scale](http://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) for combined **Roughness** track penalties.   It also implement priority shifts, addressings climbing/down-riding specifics and some other enhancements.

* The profile are generated from thew release version of template by a windows CMD script [sedbatch](https://github.com/poutnikl/Brouter-profiles/blob/master/sedbatch.bat) wit parameter "bike"

* This list is for now just a subset of all generated bike profiles.

* [**Trekking-Dry**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Dry.brf) is my default trekking profile, being identical to default configuration of the template.

* [**Trekking Wet**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-wet.brf) is modification of the above. The parameter **assign iswet=1** penalizes potencially muddy / slicky surfaces and promotes paved/main roads. Weather related priority shifts are fixed, but distinguishing weather effect on different surfaces.

* **Trekking MTBs** profiles are tuned toward more MTB-like user experience by MTB factor usage. 

  * [**Trekking MTB light** ](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-light.brf)     
  * [**Trekking MTB medium**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-medium.brf)
  * [**Trekking MTB strong**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-strong.brf)
  * [**Trekking-Fast**      ](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Fast.brf) ( "antiMTB" )

* **MTB AND MTB-light** profiles were developed with cooperation with MTBiker

  * [**MTB** ](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MTB.brf)     
  * [**MTB-light** ](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/MTB-light.brf)     

. 

* Here you can find [comments about MTB factor profile tuning.](https://github.com/poutnikl/Brouter-profiles/wiki/Trekking-MTB-Profiles---legend) 
