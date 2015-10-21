##### Bicycle Trekking profiles

* My profiles are primarily intended for bike trekking. They can be tuned toward road bikes ( Trekking-wet or Trekking-fast ) or MTB bikes ( MTB_factor +1 - +3 ), but consider usage of dedicated profiles like Fastbike/Velomobile/Pedelec profiles, or true MTB profiles.

* Profiles are based on release version of [Trekking-Poutnik template.](https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf). It implements usage of OSM tags [Smoothness](http://wiki.openstreetmap.org/wiki/Key:smoothness#Values) and  [MTB scale](http://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) for combined **Roughness** track penalties. It also involves uphill/downhillcostfactors, addressing climbing/down-riding specifics and some other enhancements.

* [**Trekking-Dry**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Dry.brf) is my default trekking profile, being identical to default configuration of the template.

* [**Trekking Wet**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-wet.brf) is penalizing muddy / slicky surfaces and promoting paved roads and mainroads. Weather related preference shifts are fixed, but the profile distinguishes weather effect on different surfaces.

* **Trekking MTBs**  [See Legend for Trekking MTB Profiles](https://github.com/poutnikl/Brouter-profiles/wiki/Trekking-MTB-Profiles---legend) are experimental, making bicycle trekking more MTB-like. 

  * [**Trekking MTB light**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-light.brf)
      * MTB_factor 0.2, penalties -0.2(unpaved)..+0.2(mainroads)
  * [**Trekking MTB medium**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-medium.brf)
      * MTB_factor 0.5, penalties -0.5(unpaved)..+0.5(mainroads)
  * [**Trekking MTB strong**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-strong.brf)
      * MTB_factor 1.0, penalties -1.0(unpaved)..+1.0(mainroads)

  * [**Trekking-Fast**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Fast.brf)
      * MTB_factor -0.5, penalties -1.0..1.0 ) )
      * It could be also called **Trekking antiMTB profile**, using negative value of _MTB_factor. This leads to a kind of fast bicycle profile, promoting paved roads, especially main roads, penalizing unpaved roads. It still remains rather Trekking profile. Standard Fastbike profile is more oriented to speed road bikes, being close to dedicated pedelec and velomobile profiles within [Brouter-web profile list]( http://brouter.de/brouter/profiles2/ )




* [**Trekking-Poutnik profile template development**](https://github.com/poutnikl/Trekking-Poutnik). The above profiles are derived from older "release"version of this template.