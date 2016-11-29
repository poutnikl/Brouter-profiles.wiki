* If you are familiar with the wiki info, you may jump to [[Getting profiles page|Getting-profiles]], eventually also [[Choosing-bicycle-profile]].

* The profiles are primarily intended for bike trekking, but some are , or can be tuned toward the road or MTB usage. The basis for profiles is the [Trekking-Poutnik template](https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf). It has many modifications wrt standard Trekking profile, like more distinguishing for cycleroutes, tunability, finer track evaluation, evaluation of OSM tags [Smoothness](http://wiki.openstreetmap.org/wiki/Key:smoothness#Values) and  [MTB scale](http://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) for combined **Roughness** track penalties.   It also implement priority shifts due weather, addresses climbing/down-riding specifics and some other enhancements.

* **Trekking-Dry** is my default trekking bike profile, being identical to default configuration of the template.

* **Trekking Wet** is modification of the above. It is applicable during wet conditions and have set ON the flag parameter iswet. It somewhat shifts [[OSM way|glossary#w]] priorities toward paved roads, but distinguishes weather effect on different surfaces. As there was recently some confusion about used iswet flag, see the [[Iswet flag page|Iswet_flag]].

* **Trekking MTBs** profiles are tuned toward more MTB-like user experience by [MTB_factor usage](https://github.com/poutnikl/Brouter-profiles/wiki/Trekking-MTB-Profiles---legend). 

  * **Trekking MTB light**
  * **Trekking MTB medium**
  * **Trekking MTB strong**
  * **Trekking-Fast**

* **MTB** AND **MTB-light** profiles were developed with cooperation with a MTBikers, involving [[MTB_factor-and-smallpaved_factor]], promoting more the small paved roads and tracks. See also  [[Trekking-MTB-Profiles---legend]].

* **NEW** - With the written permission of the MTBiker and profile author @zossebart ,
I have uploaded his ( now little outdated but useful ) [MTB profil](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/mtb-normal.brf). 
   * NEW - @zossebart created his own profile [MTB profile GitHub repository](https://github.com/zossebart/brouter-mtb)


***

* For road bikes, consider also usage of Fastbike/Velomobile/Pedelec/Recumbent profiles. Similarly, for serious MTB usage, consider true MTB profiles. See [Standard profiles](http://brouter.de/brouter/profiles2/), [Brouter discussion group](https://groups.google.com/forum/#!forum/osm-android-bikerouting) , where you can as well subscribe for [email interface](mailto:osm-android-bikerouting@googlegroups.com).
